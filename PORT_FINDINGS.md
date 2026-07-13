# Port analysis: UsefulMagic + CooParticlesAPI — 1.21.1 → 1.21.11

**Date:** 2026-07-13
**Analyst:** porting engineer (automated)
**Source jars (working copies, originals preserved):**
- `originals/CooParticlesAPI-1.21.1-2.0.0.jar` (1.17 MB, 518 classes)
- `originals/UsefulMagic-1.21.1-2.0.0.jar` (3.77 MB)

---

## 1. Immediate crash cause (the FormattedException)

Both `fabric.mod.json` files pin an **exact** Minecraft version:

```json
"depends": { "minecraft": "1.21.1", ... }
```

Fabric Loader evaluates this *before* loading any class, so it rejects the mods
on 1.21.11. This is a 2-line fix (`"1.21.1"` → `">=1.21.11"` or `"~1.21.11"`),
**but fixing it only unlocks the next layer of failures** — it does not make the
mods work. See §3–§4.

## 2. Critical distribution detail: these jars ship in Mojang mappings

Unusually for Fabric, **both jars are compiled against Mojang official mappings
(mojmap)**, not Yarn and not remapped to intermediary:

- 0 `class_XXXX` intermediary references anywhere in either jar.
- All symbols are mojmap names (`net.minecraft.core.particles.*`,
  `net.minecraft.world.phys.Vec3`, `net.minecraft.network.codec.StreamCodec`, …).
- `MANIFEST.MF` has **no** `Fabric-Mapping-Namespace` attribute; it only records
  `Built-On-Minecraft: 1.21.1`.
- CooParticlesAPI self-describes as *"Multi-platform made by CooStack"* — i.e. an
  Architectury-style multiplatform build, which is why it carries mojmap.

Meanwhile the **mixin refmaps** (`*.refmap.json`) are in **intermediary**
(`class_761`, `method_22710`, `field_3830`, …). So the two halves of each mod
assume different namespaces. This only resolves at runtime under a specific,
non-standard mapping setup — it will **not** run on a stock intermediary Fabric
runtime. This needs clarification (see "Open questions").

## 3. CooParticlesAPI — breakage inventory

### 3a. GOOD NEWS — self-contained subsystems (low risk)
- The entire custom shader/bloom pipeline is the mod's **own** OpenGL abstraction
  (`CooShaderProgram`, `GlShader`, `GlFrameBuffer`, `GlTexture`, `CooVertexFormat`,
  `SimpleVertexBuffer`, `ShaderPipe`, …) built on **raw LWJGL `GL33`** + `STBImage`.
  LWJGL/OpenGL is version-stable, so ~450 of the 518 classes are *not* coupled to
  Minecraft's fragile render API.
- **Networking is the stable path, not the risky one.** All packets use the
  1.20.5+ codec system: `CustomPacketPayload` + `CustomPacketPayload.Type` +
  `StreamCodec<RegistryFriendlyByteBuf, T>` + `ParticleTypes.STREAM_CODEC`. This
  API is essentially unchanged through 1.21.11. **Low risk.** (Contrary to the
  original assumption that networking was the highest-risk area.)

### 3b. HARD BREAKAGES — Minecraft render coupling (load-critical)
| Symbol / mixin | What it does | Change 1.21.1 → 1.21.11 | Severity |
|---|---|---|---|
| `RenderTarget.frameBufferId` (int) — read in `MinecraftHookFrameBuffer`, `MainTargetMixin` | Grabs the raw GL FBO handle of MC's main framebuffer to bind the custom bloom/ping-pong pipeline into it | The **blaze3d GPU overhaul (1.21.5/1.21.6)** replaced the raw `frameBufferId` int with a `GpuTexture`/`GpuTextureView` object model. The raw FBO id is no longer exposed the same way. **Not a rename — a redesign of the framebuffer hook.** | 🔴 Blocking |
| `WorldRendererMixin` → `LevelRenderer.renderLevel(DeltaTracker, boolean, Camera, GameRenderer, LightTexture, Matrix4f, Matrix4f)` `@Inject(TAIL)` | Runs the custom entity/particle render tick | Signature changed after 1.21.1 (added `GraphicsResourceAllocator`/FrameGraph, `LightTexture` removed, path reworked). `required:true` → **mixin apply failure crashes the game.** Callback params + body must be rewritten. | 🔴 Blocking |
| `MainTargetMixin` → `RenderTarget._resize(int,int,boolean)` `@Inject(TAIL)` | Resizes custom framebuffers with the window | `_resize`'s trailing `boolean` was dropped and the method reworked in the GPU overhaul. Injection point likely no longer matches. | 🔴 Blocking |
| `CooParticleCameraMixin` → `Camera.setup(BlockGetter, Entity, boolean, boolean, float)` | Camera hook | Needs signature re-verification against 1.21.11 mappings. | 🟠 Verify |
| `ParticleEngineMixin` / `ParticleEngineAccessor` → `ParticleEngine.tick`, `clearParticles`, `@Accessor` on `field_3830`/`field_3836`/`field_29072`/`field_3837` | Injects into the particle manager + reflectively reaches its internal maps/queues | Method targets probably survive; the **intermediary `field_*` accessor names in the refmap** must line up with the runtime mapping (see §2). Verify. | 🟠 Verify |
| `MixinMinecraft` → `Minecraft.<init>` + `getVersionType()` | Logs on startup | Low risk; `getVersionType()` presence to verify. | 🟢 Minor |

## 4. UsefulMagic — breakage inventory

| Symbol | Occurrences | Change 1.21.1 → 1.21.11 | Severity |
|---|---|---|---|
| `Item.use(...)` returning `InteractionResultHolder<ItemStack>`; `InteractionResultHolder.fail/success/pass(stack)` | **23 classes** (wands, crystals, consumables) | `InteractionResultHolder` was **removed in 1.21.2**; `Item.use` now returns `InteractionResult` (unified sealed hierarchy). Return type **and** control flow change at every call site. **Not a rename.** | 🔴 Blocking |
| `Item.appendHoverText(ItemStack, Item.TooltipContext, List<Component>, TooltipFlag)` | **31 classes** | Tooltip API changed by 1.21.6 (component-driven `TooltipDisplay` / `Consumer<Component>` sink). Signature + override must be updated. | 🔴 Blocking |
| `FallingBlockEntityAccessor` → `@Accessor field_7188` (`BlockState`) | 1 | Field likely survives; verify accessor/mapping alignment. | 🟢 Minor |
| Standard entity/item/world APIs (`Vec3`, `Level`, `LivingEntity`, `ItemStack`, `DamageSource`, `SoundEvent`, `BlockEntity`, …) | thousands | Mostly stable; expect scattered signature drift to spot-fix once compiling. | 🟠 Verify |

## 5. Why `cpool.py`-style bytecode rewriting will NOT work here

The Tellus port succeeded because its breakages were **pure renames** — the same
methods/classes under new names, identical shapes. That is not the situation here.
The blocking breakages are **structural**:

- `RenderTarget.frameBufferId` (int) → a different **object model** (`GpuTexture`).
  There is no name to swap to; the calling code must be re-authored.
- `InteractionResultHolder<ItemStack>` → `InteractionResult`: **return type change
  with different factory methods and control flow** at 23 sites.
- `renderLevel` / `_resize`: **changed parameter lists + reworked bodies** in the
  injected mixins.

Constant-pool rewriting can only substitute name/descriptor strings for symbols
that still exist with compatible shapes. It cannot restructure method bodies,
change return types coherently across call sites, or adapt to a new framebuffer
object model. **A correct port here requires source-level changes + recompilation**,
not bytecode surgery.

## 6. Environmental blockers in this session

- **Egress policy blocks the Minecraft/Fabric ecosystem.** Only Maven Central
  (`repo1.maven.org`) is reachable. `piston-meta.mojang.com`,
  `libraries.minecraft.net`, `maven.fabricmc.net`, `maven.neoforged.net`,
  `maven.parchmentmc.org` all return proxy 403/000. I therefore **cannot** download
  the 1.21.11 client jar, its mappings, Fabric API, or Fabric Language Kotlin here,
  which are prerequisites for a Loom recompile.
- **No original source.** Only compiled mojmap Kotlin bytecode is available;
  decompiling 518 Kotlin classes back to reliably-recompilable Kotlin is not
  dependable at this scale.
- **Cannot launch Minecraft** in this sandbox to satisfy the "verify it loads /
  particles still work" acceptance test.

## 7. Verdict

- **Immediate error:** trivially fixable (version pin), but insufficient on its own.
- **Full working port:** a real source-level porting project — rewrite 23 `use()`
  methods + 31 tooltip overrides in UsefulMagic, and redesign the framebuffer hook
  + 3 render mixins in CooParticlesAPI against the new blaze3d GPU pipeline — then
  recompile against 1.21.11. This is **not** achievable via `cpool.py` bytecode
  rewriting, and cannot be completed in this sandbox without ecosystem network
  access and (ideally) upstream Kotlin sources.

This is exactly the stop condition in the task brief ("a clean recompile isn't
feasible and full bytecode rewriting is the only path"), so I paused here for a
decision rather than shipping a jar that cannot load.

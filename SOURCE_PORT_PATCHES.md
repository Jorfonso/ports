# Source-port patch guide: UsefulMagic + CooParticlesAPI → Minecraft 1.21.11

Apply these against clones of the open-source repos:
- `github.com/CooStack/UsefulMagic`
- `github.com/CooStack/CooParticlesAPI`
- (shared) `github.com/CooStack/MultiLoader-Template-Kotlin-1.21.1`

These mods are **Architectury multiloader Kotlin** projects using **Mojang
mappings**, so the source symbol names match the mojmap names below verbatim.
Patches are grouped: **P0** = version bumps, **P1/P2** = mechanical (compiler-guided,
safe), **P3** = render redesign (needs a person fluent in the new blaze3d GPU
pipeline). Confidence tags: `[HIGH]` documented change, `[VERIFY]` confirm exact
signature against real 1.21.11 mappings before finalizing.

---

## P0 — Version bumps (`gradle.properties` / `libs.versions.toml`) `[VERIFY versions]`

Bump the multiloader template to 1.21.11. Set to the actual latest patch releases
for 1.21.11 (check each project's maven metadata):

```properties
minecraft_version=1.21.11
# Mojang mappings channel pinned to 1.21.11 (parchment optional, must match 1.21.11)
fabric_loader_version=<latest>          # >=0.16.x
fabric_api_version=<1.21.11 build>      # e.g. 0.11x.x+1.21.11
fabric_kotlin_version=<latest FLK>
neoforge_version=<1.21.11 build>
architectury_version=<1.21.11 build>
architectury_loom / loom version=<supporting 1.21.11>
```

Also update every `fabric.mod.json` in both mods:
```json
"depends": { "minecraft": ">=1.21.11", ... }   // was "1.21.1"
```
(Prefer `">=1.21.11"` or `"~1.21.11"` over an exact pin so future patch releases
don't re-break it.)

---

## P1 — UsefulMagic: `Item.use()` return type `[HIGH]`

`InteractionResultHolder` was **removed in 1.21.2**. `Item.use` now returns
`InteractionResult`. **23 files** (exact list):

```
items/DebuggerItem
items/consumer/LargeManaRevive     items/consumer/ManaCrystal      items/consumer/ManaRevive
items/consumer/ManaStar            items/consumer/PurpleManaCrystal items/consumer/PurpleManaStar
items/consumer/RedManaCrystal      items/consumer/RedManaStar       items/consumer/SmallManaRevive
items/misc/TutorialBookItem        items/prop/DefendCoreItem        items/prop/FlyingRuneItem
items/prop/SkyFallingRuneItem      items/weapon/MagicAxe
items/weapon/wands/AntiEntityWand  items/weapon/wands/DiamondWand   items/weapon/wands/ExplosionWand
items/weapon/wands/GoldenWand      items/weapon/wands/HealthReviveWand
items/weapon/wands/NetheriteWand   items/weapon/wands/WandItem      items/weapon/wands/WandOfMeteorite
```
(Most wands extend `WandItem`; several only inherit `use()`, so the real override
count is lower — the compiler will pinpoint each.)

**Transformation** (Kotlin), e.g. `WandItem.use`:

```kotlin
// BEFORE (1.21.1)
override fun use(world: Level, user: Player, hand: InteractionHand): InteractionResultHolder<ItemStack> {
    val stack = user.getItemInHand(hand)
    val canUse = if (!world.isClientSide) /* ... */ else /* ... */
    if (!canUse) return InteractionResultHolder.fail(stack)
    user.startUsingItem(hand)
    return InteractionResultHolder.consume(stack)
}

// AFTER (1.21.11)
override fun use(world: Level, user: Player, hand: InteractionHand): InteractionResult {
    val stack = user.getItemInHand(hand)          // keep if still needed elsewhere
    val canUse = if (!world.isClientSide) /* ... */ else /* ... */
    if (!canUse) return InteractionResult.FAIL
    user.startUsingItem(hand)
    return InteractionResult.CONSUME
}
```

Mechanical replacements (drop the `import net.minecraft.world.InteractionResultHolder`):
| 1.21.1 | 1.21.11 |
|---|---|
| `InteractionResultHolder<ItemStack>` (return type) | `InteractionResult` |
| `InteractionResultHolder.success(stack)` | `InteractionResult.SUCCESS` |
| `InteractionResultHolder.consume(stack)` | `InteractionResult.CONSUME` |
| `InteractionResultHolder.fail(stack)` | `InteractionResult.FAIL` |
| `InteractionResultHolder.pass(stack)` | `InteractionResult.PASS` |
| `super.use(world, user, hand)` | now returns `InteractionResult` (no generic) |

Note `[VERIFY]`: 1.21.2 made `InteractionResult` a sealed hierarchy; `SUCCESS`
maps to client+server success. If any wand relied on client-only vs server-only
success, pick `SUCCESS_SERVER`/`SUCCESS` accordingly — but the plain constants
above are the correct default port. The held `ItemStack` is no longer carried in
the result (the game reads the hand stack directly); if any `use()` swapped the
returned stack, move that to mutate the hand stack instead.

---

## P2 — UsefulMagic: `Item.appendHoverText()` signature `[VERIFY]`

Tooltip API changed by ~1.21.6 to a component-display + consumer sink. **31 files**
(LargeManaBottle, LargeManaRevive, ManaCrystal, ManaGlassBottle, ManaRevive,
ManaStar, PurpleManaCrystal/Star, RedManaCrystal/Star, SmallManaGlassBottle,
SmallManaRevive, DefendCoreItem, FlyingRuneItem, FriendBoardItem, SkyFallingRuneItem,
and wands: AntiEntity, Copper, Diamond, Explosion, Golden, HealthRevive, Iron,
Lightning, Netherite, Stone, Wand(base), WandOfMeteorite, Wooden).

```kotlin
// BEFORE (1.21.1)
override fun appendHoverText(stack: ItemStack, context: Item.TooltipContext,
                             tooltip: MutableList<Component>, tooltipFlag: TooltipFlag) {
    super.appendHoverText(stack, context, tooltip, tooltipFlag)
    tooltip.add(Component.translatable("item.wand.damage"))
}

// AFTER (1.21.11)  [VERIFY exact param types against 1.21.11 mappings]
override fun appendHoverText(stack: ItemStack, context: Item.TooltipContext,
                             displayComponent: TooltipDisplay, textConsumer: Consumer<Component>,
                             tooltipFlag: TooltipFlag) {
    super.appendHoverText(stack, context, displayComponent, textConsumer, tooltipFlag)
    textConsumer.accept(Component.translatable("item.wand.damage"))
}
```
Replace `tooltip.add(x)` → `textConsumer.accept(x)`; add
`import net.minecraft.world.item.component.TooltipDisplay` and
`import java.util.function.Consumer`.

---

## P3 — CooParticlesAPI: render pipeline `[HIGH that it changed; template VERIFY]`

This is the hard part: the **blaze3d GPU overhaul (1.21.5/1.21.6)** replaced the raw
`RenderTarget.frameBufferId` (int) with a `GpuTexture`/`GpuTextureView` object model,
and reworked `LevelRenderer.renderLevel` / `RenderTarget` resize.

### P3a — `MinecraftHookFrameBuffer` (`renderer/shader/glsl/MinecraftHookFrameBuffer.kt`)
Currently returns `mcFrame.frameBufferId` (raw GL FBO int) so the custom bloom/
ping-pong GL33 pipeline can bind MC's framebuffer. On 1.21.11 that int is gone.
**Re-author** to obtain the FBO/attachments from the new API, e.g. read the
`GpuTexture` color/depth attachments from `RenderTarget` and either (a) bind their
underlying GL ids via the GPU backend, or (b) migrate the hook to the new
`RenderPipeline`/`GpuDevice` abstraction. This is a genuine redesign, not a rename —
scope it as the primary CooParticlesAPI task.

### P3b — `MainTargetMixin` (`@Mixin(RenderTarget) _resize`)
```java
// BEFORE: @Inject(method="_resize", at=@At("TAIL"))
//         public void resize(int width, int height, boolean clearError, CallbackInfo ci)
```
The trailing `boolean` was dropped and `_resize` reworked. Re-target to the current
resize method and drop the `boolean` param; keep the "only act on the main render
target" guard using the new attachment identity instead of `frameBufferId`. `[VERIFY]`

### P3c — `WorldRendererMixin` (`@Mixin(LevelRenderer) renderLevel`)
```java
// BEFORE (1.21.1) @Inject(method="renderLevel", at=@At("TAIL"))
// void render(DeltaTracker, boolean, Camera, GameRenderer, LightTexture, Matrix4f, Matrix4f, CallbackInfo)
```
`renderLevel` gained a `GraphicsResourceAllocator`/FrameGraph param and dropped
`LightTexture` after 1.21.1. Update the `@Inject` callback params to the 1.21.11
`renderLevel` descriptor (get the two `Matrix4f` view/projection matrices from the
new signature). `required:true` → this MUST match or the game crashes on load. `[VERIFY]`

### P3d — `CooParticleCameraMixin` (`Camera.setup`), `ParticleEngineMixin`
(`ParticleEngine.tick`/`clearParticles`), `ParticleEngineAccessor` (`@Accessor`
fields `particles`/`particlesToAdd`/`trackedParticleCounts`/`trackingEmitters`),
`MixinMinecraft` (`Minecraft.<init>`): re-verify each target signature/field against
1.21.11 mappings; these are likely small signature touch-ups, not redesigns. `[VERIFY]`

---

## P4 — Networking / codecs — expected NO changes `[HIGH]`

`CustomPacketPayload` + `CustomPacketPayload.Type` + `StreamCodec<RegistryFriendlyByteBuf,T>`
+ `ParticleTypes.STREAM_CODEC` are unchanged since 1.20.5. The ~40 packet classes and
`PacketByteBuf`/codec usage should compile as-is. Just re-verify particle registration
and `ParticleTypes.STREAM_CODEC` wiring after the render fixes.

---

## Build & verify

```bash
# per mod
./gradlew build            # Fabric + NeoForge jars via Architectury
# fix remaining compiler errors (the [VERIFY] drifts surface here)
```
Then on a 1.21.11 Fabric instance: load both mods, join a world, trigger a wand
magic circle, and confirm (a) no mixin-apply/NoSuchMethod crash on startup, and
(b) custom-packet particle sync works past the 16384 cap (CooParticlesAPI's purpose).

## Order of operations
1. P0 version bumps → 2. P4 sanity (networking compiles) → 3. P1/P2 UsefulMagic
(compiler-guided, fast) → 4. P3 CooParticlesAPI render redesign (the real work) →
5. build both loaders → 6. in-game verify.

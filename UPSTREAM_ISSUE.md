# Upstream port-request issue drafts

Two drafts — post the first to **github.com/CooStack/CooParticlesAPI** and the
second to **github.com/CooStack/UsefulMagic** (search existing issues first to
avoid duplicates). CooParticlesAPI is the dependency, so it's listed first.

---

## Issue 1 — CooParticlesAPI

**Title:** Port request: Minecraft 1.21.11 (Fabric)

**Body:**

Thanks for CooParticlesAPI! Could you consider a build for **Minecraft 1.21.11**?
The latest release (1.9.2 / 2.0.0) targets 1.21.1 only, and it can't run on 1.21.11
— Fabric Loader rejects it on the `minecraft` version constraint, and there are
real API breakages beyond the version pin.

I did a bit of analysis to make this easier to scope. The main breakages 1.21.1 → 1.21.11:

- **blaze3d GPU overhaul (1.21.5/1.21.6):** `RenderTarget.frameBufferId` (raw GL FBO
  int) is gone, replaced by the `GpuTexture`/`GpuTextureView` model. `MinecraftHookFrameBuffer`
  and `MainTargetMixin` read that int to bind the custom bloom/ping-pong pipeline, so
  the framebuffer hook needs re-authoring against the new API.
- **Render mixins:** `LevelRenderer.renderLevel` changed signature (allocator/FrameGraph
  added, `LightTexture` removed) and `RenderTarget._resize` dropped its trailing
  `boolean`; `WorldRendererMixin` / `MainTargetMixin` injection points + callback
  signatures need updating (both are `required:true`).
- Minor: re-verify `Camera.setup`, `ParticleEngine.tick/clearParticles` and the
  `ParticleEngineAccessor` field targets.

Good news: the custom **LWJGL GL33** shader engine is version-independent, and the
**networking/codec layer** (`CustomPacketPayload` + `StreamCodec` +
`ParticleTypes.STREAM_CODEC`) is unchanged since 1.20.5, so those should carry over
with little or no change.

Happy to help test a 1.21.11 build. Thanks for considering it!

---

## Issue 2 — UsefulMagic

**Title:** Port request: Minecraft 1.21.11 (Fabric) — depends on CooParticlesAPI 1.21.11

**Body:**

Thanks for UsefulMagic! Could you consider a **Minecraft 1.21.11** (Fabric) build?
The latest release (2.1.0) targets 1.21.1 only and won't load on 1.21.11 (Fabric
version constraint + API breakages). This depends on a 1.21.11 CooParticlesAPI, so
it'd need to land alongside that one.

Scoping notes from a quick look at 2.x — the two breakages 1.21.1 → 1.21.11 are both
mechanical/compiler-guided:

- **`Item.use(...)`** returns `InteractionResultHolder<ItemStack>`, but that class was
  removed in 1.21.2 — `use` now returns `InteractionResult` (`.fail/success/pass/consume(stack)`
  → `InteractionResult.FAIL/SUCCESS/PASS/CONSUME`). Affects ~23 item classes (wands,
  crystals, consumables).
- **`Item.appendHoverText(...)`** signature changed (~1.21.6) to a `TooltipDisplay` +
  `Consumer<Component>` sink. Affects ~31 item classes (`tooltip.add(x)` →
  `consumer.accept(x)`).

The rest (entity/item/world/damage/networking) looks largely stable. Happy to test.
Thanks!

---

*Analysis basis: decompilation of the 1.21.1 2.0.0 Fabric jars + the documented
Minecraft 1.21.1→1.21.11 API changes. Details in this workspace's `PORT_FINDINGS.md`
and `port_map.json`.*

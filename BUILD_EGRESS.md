# Build egress + toolchain notes (from the real multiloader source)

Derived by cloning the actual source (GitHub is reachable in-session even though the
Fabric/Mojang maven hosts are not):
- `CooStack/CooParticlesAPI` branch **`multiplatform`** (version `2.4.4.4-SNAPSHOT`, MC 1.21.1)
- `CooStack/UsefulMagic` branch **`multi`** (version `3.0.3`, MC 1.21.1)

Both are **Architectury-style multiloader** repos: `settings.gradle` includes
`common`, `fabric`, `neoforge`. Key toolchain facts:
- `fabric` subproject: **`fabric-loom` 1.10-SNAPSHOT** + **`loom.officialMojangMappings()`**
  → this is why the shipped jars are Mojang-mapped; Loom fetches the MC jar **and**
  official mappings directly from Mojang's piston servers.
- `common` subproject: **`net.neoforged.moddev` (ModDevGradle) 2.0.107** + **NeoForm**
  (`neo_form_version`) + **Parchment** (`parchment_minecraft`/`parchment_version`).
- The **Fabric jar depends on `common`**, so building `:fabric` also configures/builds
  `:common` → the build needs BOTH the Fabric/Loom and the NeoForge/NeoForm/Parchment
  toolchains, plus Mojang piston + Mixin (Sponge).

## Egress allowlist — your 11 hosts are missing 4

Your environment policy currently allows (from the earlier task):
`maven.fabricmc.net, meta.fabricmc.net, libraries.minecraft.net, repo.maven.apache.org,
plugins.gradle.org, services.gradle.org, github.com, raw.githubusercontent.com,
codeload.github.com, api.github.com, maven.neoforged.net`.

**The build will 403 without these 4 additional ESSENTIAL hosts:**

| Host | Why it's required |
|---|---|
| `piston-meta.mojang.com` | MC version manifest — Loom **and** NeoForm read this to resolve 1.21.11 |
| `piston-data.mojang.com` | MC client jar **and official Mojang mappings** — this is exactly where `officialMojangMappings()` downloads from |
| `maven.parchmentmc.org` | Parchment mappings for the `common` (NeoForm) project |
| `repo.spongepowered.org` | Mixin (`org.spongepowered`) artifacts, pulled by Loom/ModDev |

**Optional (only if you also build the NeoForge/Forge targets — not needed for a
Fabric-only jar):** `nexus.jsdu.cn` (a CooStack third-party nexus referenced only in
`neoforge/build.gradle` — vet before allowing), `maven.minecraftforge.net`,
`maven.blamejared.com`.

**Not needed to build** (only to *launch* the client, which can't run in the cloud
env anyway): `resources.download.minecraft.net`, `session.minecraft.net`,
`api.minecraftservices.com`.

### Recommended complete allowlist for the new session (15 hosts)
```
maven.fabricmc.net
meta.fabricmc.net
maven.neoforged.net
maven.parchmentmc.org      # ADD
repo.spongepowered.org     # ADD
piston-meta.mojang.com     # ADD
piston-data.mojang.com     # ADD
libraries.minecraft.net
repo.maven.apache.org
plugins.gradle.org
services.gradle.org
github.com
api.github.com
raw.githubusercontent.com
codeload.github.com
```

## Version bumps (P0) — real current values → 1.21.11 targets

CooParticlesAPI `gradle.properties` (multiplatform branch) currently:
```
minecraft_version=1.21.1                         -> 1.21.11
minecraft_version_range=[1.21.1, 1.22)           -> ok (already includes 1.21.11)
neo_form_version=1.21.1-20240808.144430          -> 1.21.11-<lookup on maven.neoforged.net>
parchment_minecraft=1.21.1 / parchment_version=2024.11.17  -> 1.21.11 mappings (or drop parchment)
fabric_version=0.115.1+1.21.1                    -> <fabric-api for 1.21.11>
fabric_loader_version=0.16.9                     -> latest (>=0.16.x ok)
fabric_kotlin_version=1.13.4+kotlin.2.2.0        -> latest FLK
neoforge_version=21.1.200                         -> <neoforge for 1.21.11>
```
UsefulMagic `gradle.properties` (multi branch): same shape (version=3.0.3,
parchment_minecraft=1.21, parchment_version=2024.11.10, fabric_version=0.109.0+1.21.1).

Look up the exact 1.21.11 artifact versions once egress is open:
`https://maven.neoforged.net/#/releases/net/neoforged/neoform` (neoform),
`https://maven.parchmentmc.org` (parchment), Fabric API on `maven.fabricmc.net`.

## Build commands (new session, after egress + P0/P1/P2/P3 from SOURCE_PORT_PATCHES.md)
```bash
git clone --depth 1 -b multiplatform https://github.com/CooStack/CooParticlesAPI.git
git clone --depth 1 -b multi        https://github.com/CooStack/UsefulMagic.git
# apply version bumps + source patches, then:
cd CooParticlesAPI && ./gradlew :fabric:build   # -> fabric/build/libs/*.jar
cd ../UsefulMagic   && ./gradlew :fabric:build
```
The mechanical fixes (Item.use -> InteractionResult across 23 files; appendHoverText
signature across 31 files) and the render redesign (framebuffer/GpuTexture + render
mixins) are catalogued in `SOURCE_PORT_PATCHES.md` / `port_map.json`.

> Note: this session cannot run the build — the 4 hosts above are still 403 here, and a
> running session does not pick up an environment network-policy change. Open a NEW
> Claude Code session against the updated environment, then drive the build.

# Optimum 0.3.2 crash recovery

This note records the fixes for the Optimum 0.3.2 reports from 2026-08-01. The reports cover two render crashes, one shared-API server crash, one Windows line-ending failure, and one Windows removal failure.

## Report matrix

| Report | Evidence | Fix |
|---|---|---|
| Vigilance, `TemporalStability\GearRenderer` | `GearRenderer.OnRenderFrame` dereferenced `tripodAnim.renderer` after animation setup returned without a renderer. | Guard the shape, renderer, render callback, and state update in the Survival source donor and the exact runtime donor. Add all three methods to the Survival runtime manifest. |
| ImpureSoul3, `EntityHeadController.GetPose` | The stack shows a null `animationManager.Animator` during player tessellation. | Skip head-controller construction when the animator is absent. Rewrite the vanilla API method with a Cecil fallback that returns an empty `ElementPose`. |
| ImpureSoul3, server spawn | `server-main.log` and `server-main (1).log` show `MissingMethodException` for the two-argument `Dictionary` constructor while `AnimatorBase` initializes. | Stop shipping the shared `AnimatorBase` comparer rewrite. Keep the experiment in the source donor and test it without changing the runtime API assembly. |
| ChestyLaRue, Windows setup | Git checkout settings left CRLF content in cached sources and patch files. | Set repository EOL options during every clone, normalize generated trees, normalize `patches` and `sources`, and mark tracked text files with LF attributes. |
| KandelKitty, Windows removal | The old uninstall command embedded a quoted PowerShell command inside a registry string. | Ship `uninstall.ps1`, register its file path, and let a delayed command file remove a standalone package after PowerShell exits. Legacy in-place installs remove Optimum files and leave Vintage Story files. |

## Render recovery

`GearRenderer.Init` returns when the thunderlord shape fails to load or `AnimationUtil` cannot create a renderer. `OnRenderFrame` and `updateSuperMechState` return when the renderer is absent. The normal donor uses the source patch at [`GearRenderer.cs.patch`](../../patches/VSSurvivalMod/Systems/TemporalStability/GearRenderer.cs.patch). The Windows runtime donor uses [`GearRenderer.cs.patch`](../../patches/runtime/VSSurvivalMod/Vintagestory/GameContent/GearRenderer.cs.patch).

`Optimum.Patcher/mod-patcher.cs` selects `GearRenderer`, `Init`, `OnRenderFrame`, and `updateSuperMechState`. The launcher can transplant the guarded methods into the Survival mod copy that the package patches at startup.

## Animation recovery

`EntityPlayer.OnTesselation` creates a `PlayerHeadController` when its animation manager holds an animator. `EntityHeadController.GetPose` returns an empty `ElementPose` when the manager, animator, or named pose does not exist. The source patch covers Linux, macOS, and donor builds.

Windows keeps the vanilla API assembly as its input, so [`api-patcher.cs`](../../Optimum.Patcher/api-patcher.cs) replaces the `GetPose` method body with equivalent Cecil instructions. The patcher requires one matching method and fails when the vanilla API shape changes. This keeps a version mismatch visible during packaging.

## Shared API ABI recovery

`server-main.log` and `server-main (1).log` capture `System.MissingMethodException` while MonoMod JIT-hooks `AnimatorBase`. The failing signature uses the two-argument `Dictionary` constructor with an `IEqualityComparer<string>` parameter. The old API patcher created that method reference from the patcher's .NET runtime, while the game API resolved its framework references from a different assembly scope. The server could not bind the constructor and could not spawn the player.

Optimum 0.3.3 leaves `PatchAnimatorAnimCodeComparer` outside the runtime API path. The source donor keeps the experiment for comparison, and `AnimatorAnimCodeComparerTests` keeps its IL transformation covered. The runtime patcher preserves the vanilla shared API so an integrated server follows the vanilla `AnimatorBase` path.

## Line endings

The Bash and PowerShell bootstraps normalize C#, project files, patch files, scripts, and solution files. Git clone commands set `core.autocrlf=false` and `core.eol=lf`. The repository attributes record LF for tracked text. Runtime donor preparation applies the same patch normalization before it creates a donor project.

## Windows removal

The Windows package copies `scripts/uninstall.ps1` to the package root and writes `.optimum/standalone-install`. The installer registers the copied script with `-File`, `-NoProfile`, `-NonInteractive`, and `-WindowStyle Hidden`. The script removes shortcuts and the Optimum registry entry, starts a delayed cleanup command, and leaves the vanilla installation outside the package untouched.

## Scope limits

The `ntdll.dll` and `coreclr.dll` event entries lack a managed stack. They do not identify a separate Optimum defect, so this work does not assign those native faults to a code path. The map pre-generation question compares two designs and does not describe a failure, so it receives no code change.

The same server logs contain errors from `AttributeRenderingLibrary`, CarryOn, ForlornAdditions, MoreAnimals, ExpandedFoods, ElTrench, and other content patches. Those stacks name third-party transpilers or missing mod assets, not Optimum code. This release leaves those mod-specific errors unchanged and records them for separate compatibility work.

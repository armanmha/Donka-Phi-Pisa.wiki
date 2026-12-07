# #20 Horror shake effect to FOV

**Closed** · opened by [paoloprogram12](https://github.com/paoloprogram12) on 2026-10-16 · closed 2026-10-20

Assigned to: [airvon](https://github.com/airvon)

> Archived from the team's private repository. This is a read-only copy: the public repo [armanmha/Donka-Phi-Pisa](https://github.com/armanmha/Donka-Phi-Pisa) has the same code and commit history, but GitHub can't move pull requests and issues between repositories.

## Description

*No description.*

## Conversation

### [airvon](https://github.com/airvon) commented · 2026-10-20 17:38 UTC

Implemented as first-person head bob in bc544ae on branch `aaron-feature-horror-shake` (`Assets/SourceFiles/Scripts/CameraEffects/HeadBob.cs`, attached to PlayerFollowCamera in the PlayerRobot prefab). Bob scales with walk/sprint/crouch speed and dips on landing; tweakable in the Inspector.

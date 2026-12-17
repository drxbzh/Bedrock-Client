# Minecraft Bedrock Client — Project Bible

**Document status:** Living project document  
**Version:** 0.3 (continuity draft)  
**Last updated:** 2026-12-17  
**Purpose:** The authoritative record of project decisions, research, assumptions, and next steps.

> This is a working source of truth, not a fixed business plan. Update it as decisions are made and research is verified. Do not silently turn proposals or assumptions into confirmed requirements.

---

## 1. Project overview

The project is to build a high-quality Minecraft Bedrock client, beginning with Android and later supporting Windows PC.

The ambition is a polished client experience inspired by the quality, convenience, and visual refinement of clients such as Lunar Client, while developing its own identity. It should not feel like a crude hack menu, a generic launcher, or a random collection of unrelated mods.

The product should combine:
- A cohesive, carefully designed user experience.
- Useful in-game features and customisation.
- Strong performance and reliability.
- A practical installation and update experience.
- Ongoing compatibility work as Minecraft updates.
- Proper documentation, support, and community infrastructure.

**Primary platform:** Android  
**Secondary platform:** Windows PC

The same overall product identity and experience should carry across platforms where practical. Platform-specific implementations are acceptable where the underlying operating systems and game integrations require them.

## 2. Product philosophy

### Confirmed direction
- Quality over quantity.
- Cohesive design and polish matter as much as the feature list.
- Customisation should be extensive but curated, not overwhelming.
- The client should feel like a complete product, not a hack-menu-style mod collection.
- Performance, stability, usability, and compatibility are core product qualities.
- The product should have its own visual identity rather than copying another client's branding or interface.

### Design references and constraints
- Lunar Client is a reference for polish, convenience, and overall product quality—not something to copy.
- Feather-like convenience and finish are useful reference points.
- Flarial's visual presentation was rejected as a direction; avoid a crude or visually incoherent menu aesthetic.

### Still to define
- Product name and visual identity.
- Exact feature list and feature priorities.
- HUD and settings interaction model.
- Themes, colour systems, typography, animation, and accessibility standards.
- What belongs in the launcher versus the in-game interface.

## 3. Platforms and technical direction

### Android — first platform
Android is the initial development target. The current technical investigation focuses on existing Bedrock launcher/client projects that may provide a foundation or useful architectural reference.

The Android implementation is expected to involve Android-side launcher/application code and native integration with the game. Native Android modules (`.so`) are platform-specific.

### Windows — second platform
Windows support is part of the product direction, but the implementation has not been selected. Windows native modules (`.dll`) are not interchangeable with Android `.so` modules. Shared product logic and design may be possible, while game integration and native code may need separate implementations.

### Architecture principles
- Prefer maintainable foundations over short-term shortcuts.
- Keep platform-specific code isolated where possible.
- Treat Minecraft version compatibility as an ongoing engineering responsibility.
- Verify APIs, hooks, dependencies, and licensing before committing to a foundation.
- Do not assume a launcher, mod loader, or native module built for one platform can simply be reused on another.

## 4. Monetisation and business model

### Confirmed decisions
| Item | Decision |
|---|---|
| Free edition | $0 |
| Premium edition | Target one-time payment of **$9.99 USD** |
| Subscription | No |
| Advertising | No advertisements in the client |
| Premium ownership | Permanent unlock |
| Updates | Included |
| Artificial expiry | None |
| Promotional discount gimmicks | Not wanted |

The free edition should provide useful core functionality rather than acting as a crippled trial. Premium is a permanent upgrade, not a subscription.

The target is for Premium ownership to work across Android and Windows if technically and commercially practical. Cross-platform entitlement handling has not yet been designed or verified.

The $9.99 price is the current target and should not be casually changed. Revisit it only after the premium feature scope and actual costs are better understood.

### Business sustainability
Revenue should eventually help cover:
- Development costs and tools, including AI subscriptions.
- Hosting and infrastructure.
- Support and operational costs.
- Fair compensation for development work as the project grows.

### Still to define
- Exact Free versus Premium feature split.
- Payment providers and platform-specific store fees.
- Cross-platform account and entitlement system.
- Refund, purchase restoration, and licence-transfer policies.
- Taxes, regional pricing, and legal/business structure.

## 5. Support, documentation, and community

Support is a core part of the product, not a late-stage extra.

The project should plan for:
- An official website.
- A Discord community.
- Clear installation and setup guides.
- Documentation and troubleshooting material.
- A bug-reporting process.
- A public roadmap.
- A support contact or ticket process.
- Release notes and compatibility information.

The support model, documentation structure, and community workflows should be designed alongside the product rather than postponed until launch.

## 6. Technical research: candidate foundations

The following are research findings and working assessments, not a final foundation decision. Repository state, licence files, dependencies, and compatibility must be checked against the exact revisions used before adoption.

### 6.1 LeviLauncher (Android)

**Current assessment:** Leading Android foundation candidate; not officially selected.

Research discussed so far:
- Provides a more established Android launcher structure and game/version management.
- Has native `.so` mod-loading infrastructure and a native preloader/mod ecosystem.
- Android-side code reportedly uses Java/Kotlin and Android ViewBinding.
- Its Android `MinecraftActivity` reportedly extends Minecraft's Android `MainActivity`.
- Important source areas identified for further inspection include `MinecraftRuntimePreparer`, `ModManager`, and `ModNativeLoader`.
- The native preloader reportedly contains capabilities such as memory hooks, binary patches, signature scanning, vtable manipulation, game hooks, input handling, and a Mod Menu bridge.
- The Android repository was reported as Apache-2.0 in earlier research; verify the current licence and all bundled components.
- A Windows counterpart exists, but its repository was reported as GPL-3.0-only. Treat the Windows project as a separate licensing and architecture question.

**Unverified items**
- Whether the current installation flow works directly with a legitimate Play Store Minecraft installation on the intended devices and versions.
- Exact current game-version compatibility.
- Current repository health, maintenance activity, and build reproducibility.
- Full dependency/submodule licence inventory.
- Practical constraints on modifying, redistributing, or packaging the game/client.

### 6.2 CaramelClient

**Current assessment:** Useful architecture and in-game UI reference; not selected as the foundation.

Research discussed so far:
- Uses a native mod architecture referred to as SweetLoader.
- Uses Dear ImGui for native in-game UI.
- Provides examples of HUD editing and native interface integration.
- Main repository was reported as Apache-2.0; verify current licence and all dependencies.
- Its installation flow was reported as more cumbersome than LeviLauncher's and may require importing a Minecraft APK; verify current behaviour before relying on this.
- No equivalent established Windows counterpart was identified in the research so far.
- Compatibility information may be inconsistent and needs direct validation.

### 6.3 Xelo Client

**Current assessment:** Feature and implementation reference, not a preferred foundation at this stage.

Research discussed so far:
- Includes themes/customisation and shader/performance-related features.
- Repository was reported as GPL-3.0.
- Can inform feature research, but its licence and architecture need review before any code reuse.

### 6.4 Licensing and third-party code

A project's top-level licence does not automatically clear every dependency, submodule, bundled library, asset, or copied code segment.

Before adopting or redistributing any foundation:
1. Identify the exact repository revision.
2. Read the top-level licence.
3. Inventory dependencies, submodules, bundled binaries, and assets.
4. Check each component's licence and redistribution conditions.
5. Record attribution and notice requirements.
6. Assess whether the resulting combination is compatible with the intended commercial distribution.
7. Avoid reusing names, logos, or branding without permission.

No candidate is commercially cleared merely because its main repository appears to use a permissive licence.

## 7. Technical risks and constraints

- Native hooks and binary patches depend on Minecraft internals and may break when Minecraft updates.
- Compatibility work may become a recurring maintenance burden.
- Android and Windows native integrations are distinct.
- Device diversity on Android creates testing and performance challenges.
- Installation and update workflows must respect legitimate Minecraft ownership and platform restrictions.
- Third-party licences may constrain how code can be combined, modified, or distributed.
- The project must avoid promising compatibility with versions or devices that have not been tested.

## 8. Roadmap

The roadmap is milestone-based. Do not skip foundation validation in favour of building a large feature list on an unverified technical base.

### Milestone 0 — Project definition
- [x] Establish the product vision and Android-first direction.
- [x] Establish the initial monetisation direction.
- [x] Establish that support and documentation are first-class requirements.
- [x] Create this living Project Bible as the source of truth.
- [ ] Define project name and identity when ready.

### Milestone 1 — Android foundation validation
**Current milestone**

1. Complete source-level architecture comparison of LeviLauncher and CaramelClient.
2. Audit dependencies and licences for the leading candidates.
3. Verify the legitimate Minecraft installation workflow.
4. Verify target Minecraft version compatibility.
5. Decide whether LeviLauncher is a suitable foundation, whether CaramelClient is more appropriate, or whether a different architecture is needed.
6. Build an unmodified development APK from the selected candidate.
7. Test launching with a legitimate Minecraft installation on a real Android device.
8. Load a minimal custom native module.
9. Display a simple custom HUD element in-game.
10. Measure basic performance and stability.
11. Test what breaks, and what repair work is required, after a Minecraft update.
12. Record findings and update this document before committing to the next stage.

**Exit condition:** A repeatable proof of concept demonstrates that the chosen Android foundation can launch the game, load a custom module, and display a basic in-game element on a real device, with licensing and compatibility risks understood well enough to proceed.

### Milestone 2 — Product and architecture specification
- Define the client/launcher boundary.
- Define native module interfaces and lifecycle.
- Define settings, profiles, HUD, and configuration storage.
- Define update and compatibility strategy.
- Define logging, diagnostics, crash handling, and bug-reporting support.
- Decide which systems can be shared with Windows.

### Milestone 3 — Core product prototype
- Build the first cohesive launcher experience.
- Build the in-game UI foundation.
- Implement a small set of high-value features.
- Establish settings and customisation foundations.
- Test performance, stability, and usability.

### Milestone 4 — Windows feasibility and implementation
- Research Windows Bedrock integration independently.
- Review licensing implications of any Windows-side foundation.
- Decide whether to share code or maintain platform-specific implementations.
- Build and test a Windows proof of concept before promising feature parity.

### Milestone 5 — Release preparation
- Finalise Free/Premium scope.
- Implement purchases, restoration, and cross-platform entitlement if feasible.
- Establish website, Discord, docs, roadmap, support, and bug reporting.
- Create a compatibility matrix and release process.
- Conduct licensing, security, privacy, and distribution reviews.
- Run closed testing before public release.

## 9. Current status and immediate next task

**Status:** Pre-development research. No foundation has been officially selected, and no prototype has yet been built or tested on a physical device.

**Immediate next task:** Finish the Android foundation comparison and verification, starting with the LeviLauncher Android source architecture and installation workflow, then compare against CaramelClient. Keep conclusions evidence-based and clearly label anything not verified.

The user has not yet downloaded source code or set up the development environment. Do not assume a local build or physical-device test has happened.

## 10. Decision log

| Date | Decision / finding | Status |
|---|---|---|
| 2026-12-17 | Android is the primary platform; Windows PC is the secondary platform. | Confirmed |
| 2026-12-17 | Aim for a polished, cohesive client with its own identity; Lunar is a quality reference, not a template to copy. | Confirmed |
| 2026-12-17 | Free edition plus permanent one-time Premium unlock; no subscriptions or in-client ads. | Confirmed |
| 2026-12-17 | Premium target price is $9.99 USD; do not casually change it. | Confirmed target |
| 2026-12-17 | Updates are included; no artificial expiry or promotional discount gimmicks. | Confirmed |
| 2026-12-17 | Support, docs, website, Discord, bug reports, and roadmap are core product requirements. | Confirmed |
| 2026-12-17 | LeviLauncher Android is the leading foundation candidate. | Provisional; not selected |
| 2026-12-17 | CaramelClient is a useful native UI/architecture reference. | Research assessment |
| 2026-12-17 | Xelo Client is a feature reference, not the current preferred foundation. | Research assessment |

## 11. How this document must be maintained

1. This file is the project's source of truth across conversations.
2. Preserve confirmed decisions unless the user explicitly changes them.
3. Label new ideas as **Proposed** until accepted.
4. Label technical claims as **Verified**, **Reported**, or **Unverified** as appropriate.
5. Include links, repository revisions, and evidence for technical research when available.
6. Record meaningful decisions in the decision log with dates.
7. Update the current milestone and immediate next task whenever progress changes.
8. Do not repeat completed research without a reason; revisit it when versions, licences, or evidence change.
9. Do not claim that code has been built, tested, or deployed unless that actually happened.
10. Keep the document useful and readable. It should capture decisions and context, not every conversational detail.

---

## Appendix A — Continuity handoff for a new conversation

Use this instruction when starting a new project conversation and attach the latest `PROJECT_BIBLE.md`:

> We are continuing an existing Minecraft Bedrock client project. Read the attached `PROJECT_BIBLE.md` first and treat it as the authoritative source of truth.
>
> Preserve all confirmed decisions. Do not casually change the $9.99 USD one-time Premium target, the free edition, the no-subscription/no-advertising model, the Android-first platform order, or the requirement for proper support and documentation.
>
> Clearly distinguish confirmed decisions, proposals, reported findings, and verified facts. Do not repeat research already completed unless it needs verification or has become outdated.
>
> Identify the current milestone and its immediate next unfinished task, then continue that work. Do not restart the project or produce a generic new plan. Update the Project Bible when a meaningful decision or verified research result is established.
>
> Be practical and direct. Research and carry out tasks independently when possible, but never claim to have built, tested, or verified something that has not actually been tested.

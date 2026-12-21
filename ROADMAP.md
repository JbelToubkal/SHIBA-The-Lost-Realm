SHIBA: THE LOST REALM

DEVELOPMENT ROADMAP

Version: 1.0
Platform: Android
Engine: Unity
Genre: 3D Fantasy Action RPG
Development Strategy: Incremental, milestone-based development

---

1. Project Objective

Build a complete 3D Fantasy Action RPG for Android.

The first objective is to deliver a stable playable prototype featuring:

- SHIBA as the playable character.
- Third-person camera.
- Mobile touch controls.
- Player movement.
- Basic combat.
- Enemy AI.
- Health and damage systems.
- A small explorable environment.
- A first playable quest.

The project must prioritize playable functionality over visual complexity.

2. Development Principles

1. Inspect the existing repository before modifying files.
2. Never overwrite working systems without reviewing them.
3. Build one milestone at a time.
4. Keep systems modular and maintainable.
5. Test every major feature.
6. Optimize for Android from the beginning.
7. Avoid unnecessary paid assets and dependencies.
8. Do not claim tests or builds succeeded unless actually executed.
9. Use Git commits to preserve stable milestones.
10. Do not introduce Web3 or blockchain features into the initial MVP.

3. Milestone 0 — Project Inspection

Status: NOT STARTED

Tasks:

- Inspect repository structure.
- Identify existing Unity project files.
- Check Unity version.
- Inspect existing assets and scripts.
- Identify missing project configuration.
- Review AGENTS.md and GAME_BIBLE.md.
- Prepare the development environment.

Acceptance criteria:

- Repository structure documented.
- Existing code and assets understood.
- No existing work overwritten.
- Initial technical plan approved.

4. Milestone 1 — Unity Foundation

Status: NOT STARTED

Tasks:

- Create or validate Unity project.
- Configure Android Build Support.
- Configure Android package identifier.
- Configure input system.
- Establish folder architecture.
- Create initial game scene.
- Configure Git and .gitignore.
- Verify Android build configuration.

Acceptance criteria:

- Project opens without critical errors.
- Initial scene loads.
- Android build configuration is valid.

5. Milestone 2 — SHIBA Player Prototype

Status: NOT STARTED

Tasks:

- Create or import SHIBA character.
- Implement third-person movement.
- Implement camera follow.
- Add camera rotation.
- Add mobile joystick.
- Add movement animations.
- Implement basic player state management.

Acceptance criteria:

- SHIBA moves correctly.
- Camera follows the player.
- Touch controls work.
- No critical movement bugs.

6. Milestone 3 — Combat System

Status: NOT STARTED

Tasks:

- Implement light attack.
- Implement heavy attack.
- Implement dodge.
- Create player health system.
- Create damage calculation.
- Implement enemy health.
- Add attack animations.
- Add combat feedback.

Acceptance criteria:

- Player can attack enemies.
- Damage is calculated correctly.
- Health decreases correctly.
- Player can receive damage.
- Combat works with touch controls.

7. Milestone 4 — Enemy AI

Status: NOT STARTED

Tasks:

- Create first enemy.
- Implement idle behavior.
- Implement detection range.
- Implement player pursuit.
- Implement attack behavior.
- Implement damage reactions.
- Implement death behavior.
- Add basic enemy animations.

Acceptance criteria:

- Enemy detects the player.
- Enemy follows the player.
- Enemy attacks within range.
- Enemy can be defeated.

8. Milestone 5 — Shiba Village

Status: NOT STARTED

Tasks:

- Build the initial village environment.
- Add terrain and vegetation.
- Add village buildings.
- Add lighting and atmosphere.
- Add NPC characters.
- Implement interaction system.
- Introduce the village elder.
- Add the first quest.

Acceptance criteria:

- Player can explore the village.
- NPC interaction works.
- First quest can be accepted.

9. Milestone 6 — Quest and Progression Systems

Status: NOT STARTED

Tasks:

- Create quest data structure.
- Implement quest objectives.
- Implement quest completion.
- Add XP system.
- Add player leveling.
- Add reward system.
- Add basic inventory.

Acceptance criteria:

- Player can complete a quest.
- XP is awarded correctly.
- Player progression is saved.

10. Milestone 7 — Chapter 1

Status: NOT STARTED

Chapter: The Awakening

Locations:

- Shiba Village.
- Forest Path.
- Ancient Shrine.
- Forest Guardian Arena.

Tasks:

- Connect the chapter locations.
- Add enemies and encounters.
- Add environmental exploration.
- Add story interactions.
- Implement the Forest Guardian boss.
- Add boss rewards.
- Implement chapter completion.

Acceptance criteria:

- Chapter 1 can be completed from beginning to end.
- Boss encounter works.
- Player receives the chapter reward.
- Progression is saved.

11. Milestone 8 — Android Optimization

Status: NOT STARTED

Tasks:

- Profile CPU and GPU performance.
- Optimize textures and materials.
- Optimize lighting.
- Implement object pooling where appropriate.
- Reduce unnecessary allocations.
- Optimize asset loading.
- Test memory consumption.
- Test on real Android devices.
- Add graphics quality settings.

Acceptance criteria:

- Stable performance on the declared target devices.
- No critical crashes.
- No severe memory issues.
- Touch controls remain responsive.

12. Milestone 9 — Save and Load

Status: NOT STARTED

Tasks:

- Design save data structure.
- Save player progression.
- Save inventory.
- Save completed quests.
- Implement loading.
- Handle corrupted or missing save data.

Acceptance criteria:

- Player progress survives restarting the game.
- Invalid save data is handled safely.

13. Milestone 10 — First Android Release Candidate

Status: NOT STARTED

Tasks:

- Complete regression testing.
- Fix critical bugs.
- Validate Android build settings.
- Generate APK or AAB.
- Install and test on a real device.
- Prepare release documentation.

Acceptance criteria:

- Complete playable Chapter 1.
- No known critical bugs.
- Android build successfully installed and tested.

14. Future Development

These features are outside the initial MVP:

- Additional kingdoms and regions.
- Advanced crafting.
- Expanded skill trees.
- Mounts and companions.
- Multiplayer.
- Additional bosses.
- Optional Shibarium integration.

They must only be considered after the initial game is stable.

15. Project Management Rules

Every task must have:

- A clear objective.
- A defined implementation scope.
- Acceptance criteria.
- A testing procedure.
- A Git commit when completed.

Allowed task statuses:

- "TODO"
- "IN_PROGRESS"
- "BLOCKED"
- "DONE"

A milestone cannot be marked "DONE" until its acceptance criteria are verified.

16. Current Priority

FIRST ACTION: Milestone 0 — Project Inspection

Do not start implementing gameplay systems until the existing repository has been inspected.

The project manager must report:

1. Current repository structure.
2. Existing Unity project status.
3. Missing files and dependencies.
4. Technical risks.
5. Recommended next implementation task.

---

Core objective: Build a real, stable, playable Android game through verified development milestones.

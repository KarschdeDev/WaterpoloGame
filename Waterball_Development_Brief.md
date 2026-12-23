# Wasserball — Development Brief for the AI

## 1. Assignment and product concept

Develop a playable, realistic 3D water polo game called **Wasserball** using Unreal Engine 5 and original or properly licensed Blender assets. Direct control, team tactics, and presentation should draw inspiration from modern sports games such as FIFA/EA Sports FC. Water polo is the reference for movement, rules, positions, and gameplay. Do not copy third-party logos, sounds, interfaces, or models.

The first goal is a complete single-player match with selectable real-world teams against an AI-controlled opponent. The user controls multiple players over the course of the match, one at a time, and can switch between them. All other players on both teams act autonomously. Multiplayer is a future goal and is outside the playable scope of the first version.

This document is the implementation brief. Work in stages, verify each milestone in the editor, and document the tests actually performed. Mark missing information and make sensible, reversible default decisions. Do not claim completion while important rules or features remain unverified.

## 2. Scope and priorities

### First version

- Main menu, team selection for both sides, lineup, match start, pause, settings, and results screen.
- Standard water polo with seven players per side at the start, AI teammates, opponents and goalkeepers, manual player switching, and legal substitutions.
- Passing, swimming, dribbling, shooting, defending, blocking, and goalkeeper actions with clear ball possession.
- Pool, water, goals, match clock, shot clock, periods, fouls, exclusions, penalty throws, and restarts. The goal is to implement all current World Aquatics rules applicable to standard water polo.
- A sideline TV camera on the long side of the pool, oriented toward the goal being attacked and the direction of play of the selected team. See section 6.
- Visible referee decisions, whistle sounds, indicators, and restarts. Keep rule enforcement and simulation independent of animation and rendering.
- A clear project structure, Blender import workflow, reproducible tests, and straightforward setup and extension instructions.
- Windows PC play with Xbox controller support and keyboard/mouse controls. Plan for a Steam release of the PC version.

### Later

Online and local multiplayer, matchmaking, leagues, career mode, extensive stadium content, and commentators. Plan an architecture that can later run inputs, game state, and decisions through an authoritative server. The first version must not depend on networking. Separate formats such as 4x4 and beach water polo are initially outside standard-game scope and can be added later.

Plan for a later mobile version, starting with Android. Keep the PC release as the initial target and preserve a practical path to a separate mobile build.

## 3. Binding rules reference

The primary source is the official World Aquatics rulebook, **Part Six: Water Polo Rules**, including relevant appendices, definitions, and official amendments for standard play. At the time of research on 22 December 2026, the official overview lists the 26 November 2026 edition as current. Check the effective version again when implementation begins and obtain the applicable edition. The November PDF could not be fully reviewed when this brief was written. The notes below are therefore not a complete list of rules.

- [Current World Aquatics competition regulations](https://www.worldaquatics.com/rules/competition-regulations)
- [November 2026 official PDF](https://resources.fina.org/fina/document/2026/11/26/a63658dd-6078-4ef8-ab2a-2da081347f6b/_2026-11-26_World-Aquatics_CR.pdf)
- [February 2026 archived PDF](https://resources.fina.org/fina/document/2026/02/18/e6815ecc-06d9-4f0b-98e9-4c441cf5e6a3/2026-02-18_World-Aquatics_CR-Final.pdf)
- [World Waterpolo Referee Association notes on November 2026 changes](https://wwpra.org/2026/12/01/summary-of-water-polo-rule-change-november-2026/)

### Rules verification before implementation

1. Record the official edition, date, scope, and amendments. The applicable official rulebook takes precedence if sources conflict. Do not apply 4x4 exceptions to standard play.
2. Create a rules matrix in the project. For each article and relevant exception, record the source, trigger, prerequisites, decision, consequences, restart, timers, and tests. Review general competition rules and relevant appendices as well.
3. Distinguish gameplay rules from competition administration and equipment requirements. Implement gameplay rules and record administrative or event-dependent provisions with a rationale and status. Mark unresolved cases explicitly.
4. Version rule parameters and configure them centrally. The earlier 2026 edition includes, among other values, 28 seconds of possession time and 18 seconds for certain rebounds or exclusions. Verify values and exceptions against the current edition before adopting them.
5. Create at least one positive and one negative test per rule, plus relevant boundary cases. Describe the version as rule-compliant only after a complete review.

## 4. Match flow and in-game rules

### Teams and pool

A team normally starts with six field players and a goalkeeper. Implement permitted changes to goalkeeper participation, roster size, substitutions, and personal penalties according to the rules. Playable roles include center forward, center defender, left and right wings, left and right half positions, and goalkeeper. Roles are tactically flexible. Mirror assignments correctly when the teams change ends.

Configure pool dimensions, water depth, goal size, markings, substitution areas, and distances according to the current rules and selected competition type. Unreal normally uses centimeters. Centralize conversion between meters and engine units. Verify all lines in the editor and automated tests.

### States and timing

An explicit state machine manages lineups, period starts, swim-offs, live play, free throws, penalty throws, goals, out-of-bounds balls, timeouts, exclusions, changes of ends, halftime, match end, and a tie-break if required. Rules determine when clocks run and when the ball and players become active again. Use the same simulation time for exclusion and shot clocks. Advance time during pauses and interruptions only as permitted by the rules.

Rule areas to cover

- Match start, choice of ends, swim-offs, restarts after goals and periods, timeouts, and permitted interruptions.
- Ball in play and out of bounds, goal throws, corner throws, neutral throws, and free throws, including correct locations and execution.
- Goal detection when the entire ball crosses the goal line between the posts and beneath the crossbar, including balls in flight when a clock expires and relevant touches.
- Changes of possession, shot clock, rebounds after shots, and all special reset or continuation conditions.
- Ordinary fouls, exclusion fouls, penalty fouls, personal fouls, permanent exclusions, re-entry, and eligible substitutes.
- Contact with opponents, holding, sinking, pulling back, obstruction, and misconduct under the specific rule definitions. Account for ball contact and possession status.
- The 2-meter, 6-meter, and other required lines, illegal positions, direct shots and penalties, and goalkeeper privileges, derived precisely from the rulebook.
- Match end, penalty shootouts where required, special penalties, video review, and coach challenges where applicable to the selected competition.

This is a working checklist. Take details, exceptions, and priorities from the rules matrix. The referee should whistle only for a relevant rule event. Physical contact alone does not automatically constitute a foul.

### Referee

A central rules service evaluates structured events with timestamps, participants, position, possession, and prior events. It returns a decision, rationale, rule reference, and consequences. Process each event only once. Handle priority, advantage, and timing according to the rules. Display the decision and awarded team, play a whistle, and enable the restart. Optionally animate visible referees at the poolside. Make decisions traceable in a debug log.

## 5. Controls and feel

The initial target platform is Windows PC with an Xbox controller and keyboard/mouse. Xbox controller support includes gameplay, menus, pause, and team selection. Support standard Xbox button labels, analog sticks, triggers, controller connection changes, and optional vibration. Keyboard/mouse remains fully playable. The bindings below are suggestions and should be configurable through Unreal Enhanced Input. Show input prompts in menus and set pieces.

| Action | Suggested gamepad | Suggested keyboard |
| --- | --- | --- |
| Swim and aim | Left stick, right stick | WASD, mouse |
| Accelerate | Right trigger | Shift |
| Pass | Bottom face button | E |
| Prepare and release shot | Hold and release top face button | Hold and release left mouse button |
| Switch player | Left bumper | Q |
| Block or defend | Right face button | R |
| Select target | Right stick or direction | Mouse or number keys |
| Pause | Menu button | Esc |

Show platform-appropriate controller icons. Test conflicts between aiming and movement. Make actions context-sensitive and offer remapping.

- Movement includes acceleration, stopping distance, turning inertia, and limited speed. Fast changes of direction should remain controllable.
- When swimming with the ball, it floats ahead of the body and responds to contact. Holding, picking up, and passing have clear transitions.
- Pass assistance considers direction, distance, visibility, and teammate movement. Shot strength depends on input duration, posture, pressure, and stamina. Aiming and the decision to shoot remain visible.
- Defense supports positioning, blocking, winning the ball, and legal challenges. Actions have animations and limited timing windows. Fouls may result from actual rule events caused by these actions.
- Player switching prioritizes useful defenders or open passing options. Selection markers and brief feedback show who is controlled. Make goalkeeper control optional.
- Stamina moderately affects sprinting, shooting, and positioning. HUD and animation communicate fatigue. AI players operate under the same constraints.

## 6. Camera and visual presentation

The preferred camera sits outside the pool on a **long sideline**. It looks diagonally toward the attacking area in front of the opposing goal. It follows the ball and controlled player, keeping the goal, center, and passing options in view where possible. Maintain a consistent sense of attacking direction. The long-side position and view toward the opposing goal are the interpretation of the requested perspective. Offer a second sideline and an orientation toggle in camera settings so the view can be adjusted.

- Configure height, distance, field of view, and smooth tracking as data parameters. Adjust framing dynamically for counterattacks and set pieces.
- Avoid abrupt mirroring during an attack. Show changes of ends during a break or with a controlled transition.
- Mark the ball and active player. Reduce occlusion by water, goals, and bodies. An optional close-up after a goal must not delay the restart.
- Render a realistic water surface with reflections, splashes, and local waves. Show submerged parts of characters and goals convincingly. Measure performance on target hardware.
- The HUD shows score, period, match clock, shot clock, possession, active player, stamina, and referee decisions. Provide readable contrast, scalable text, color alternatives, and separate audio settings.

## 7. Team and goalkeeper AI

Use shared tactical coordination per team and individual decisions per player. State Trees, Behavior Trees, or comparable understandable state logic are options. Update decisions at intervals and run movement continuously. Provide a debug view for roles, target points, and reasons for decisions.

### Attack

In settled attack, the team typically forms a semicircle in front of the opposing goal around the center. Wings and half positions maintain spacing, offer passing lanes, and move with the ball and defenders. The center seeks position near the goal. The center defender tracks the center. The formation is dynamic and breaks up during counterattacks, numerical advantages, and rotations.

AI evaluates open passing lanes, goal angle, distance, pressure, time, and stamina. It can pass, swim, rotate, attempt a shot, or retain possession. A teammate offers a passing option to the human ball carrier. Avoid constant blind shooting and synchronized movement by every player.

### Defense

After losing possession, players swim back quickly and assign opponents. Defenders cover dangerous passing lanes, goal-side positions, and the center. Switch between close marking and zone defense according to tactics. When outnumbered, shift compactly and block shooting lanes. AI accounts for collisions, legal constraints, and fatigue.

### Goalkeeper

Position between the ball and goal, facing according to the shooting angle. React to visible shooting motion. Animate lateral movement, rising out of the water, blocking, catching, and rebounds. Perception, reaction time, and reach limit defense. Decisions must not use knowledge of future ball positions.

### Difficulty

Provide at least easy, normal, and hard. Vary reaction time, decision quality, aim assistance, and tactical coordination. Do not give AI illegal actions or special physics privileges. Test counterattacks, the semicircle, center duels, and numerical advantages separately.

## 8. Unreal architecture

Use an installed stable UE5 version and document the exact version. Prefer C++ for simulation and rules, and Blueprints for assets, animation, UI, and configuration. If using Blueprints only, keep the same responsibilities separate and document the decision.

Suggested components

- `WaterballGameMode` for match flow and start configuration, `WaterballGameState` for public score and time.
- `WaterballPlayerController` for input, camera, selection, and switching controlled characters.
- `WaterballCharacter` for swimming movement, animation, and action states, with components for stamina and ball interaction.
- `WaterballBall` for flight, water contact, possession, and goal-line events. Ensure unique possession transitions.
- `WaterballRules` for versioned rules and decisions, `WaterballReferee` for presentation and execution.
- `WaterballTeamAI` for formation and assignments, with individual AI for action selection and movement targets.
- Data Assets or Data Tables for teams, player attributes, rule profiles, and tactics. UI reads match state through events.

Keep simulation state, input intentions, and rules separate. For future networking, trigger actions through a shared interface, use reliable event IDs, and keep authority independent of local UI. Promise determinism only where it is actually guaranteed. Use appropriate time steps for physics and animation and test at low frame rates.

### Platform and release plan

- **Windows PC:** Make the game fully playable with an Xbox controller or keyboard and mouse. Test controller navigation from launch through team selection, gameplay, pause, and results. Provide focus indicators, remappable inputs, and a way to recover when a controller disconnects. Test on a physical Xbox controller where available.
- **Steam:** Prepare a distributable Windows build and plan publication through Steam. Keep store integration optional so local development works without Steam. Verify current Steamworks onboarding, build upload, store page, content rating, controller support, and release requirements before publishing. The developer account owner handles agreements and final publication approval. Document packaging and release steps.
- **Android later:** Keep gameplay rules and simulation independent of platform-specific input and rendering. Use an input abstraction for touch controls, virtual sticks, contextual buttons, and optional external controllers. Plan scalable water effects, character detail, animation budgets, UI safe areas, and mobile performance settings. Validate UE5 Android support and device requirements when porting. Test touch ergonomics, frame rate, memory, battery and thermal behavior on representative devices. Android packaging and store submission are a later milestone and require device testing and current store compliance checks.

The first release targets Windows PC and Steam. Android is a planned port with its own acceptance tests and may require visual and control adaptations.

## 9. Blender and animation

Create a modular, stylistically consistent set in Blender comprising a human body, water polo cap, swimwear, ball, goal, pool edge, and markings. Derive different body shapes and appearances from compatible shared rigs. Do not reproduce real faces without appropriate rights.

### Pipeline

#### Reference images and AI-assisted 3D generation

The developer will provide reference images for character bodies, silhouettes, and other shapes. Use these images as input to an appropriate AI-assisted image-to-3D workflow, then bring the generated meshes into Blender for editing. Blender may require an add-on or an external generation service. Verify the chosen tool's capabilities, licensing, data handling, and export format before use. Do not assume that Blender alone can generate a production-ready model from one image.

1. Review the reference image and identify the intended shape, proportions, scale, and style. Request additional views when depth or hidden surfaces cannot be inferred reliably.
2. Generate a draft 3D mesh with the selected tool. Record the reference, tool, settings, and asset provenance. Use only images and outputs with appropriate usage rights.
3. Inspect the result in Blender from all angles. Correct anatomy, proportions, symmetry, hands, and water-polo equipment as needed. Clean geometry, retopologize deformation areas, unwrap UVs, and prepare materials and textures.
4. Fit the shared character skeleton, weight-paint and test swimming, throwing, and blocking poses. Check for clipping and deformation. For non-character shapes, prepare collision and detail levels as appropriate.
5. Export the approved asset to Unreal Engine 5 and verify scale, materials, rigging, and animation in the editor. Keep the editable `.blend` source and document the generation and cleanup steps. Regenerate or manually refine assets that fail these checks.

Single-image generation can leave unseen surfaces inaccurate. Treat generated geometry as a starting point and verify it against the reference before acceptance. Keep the pipeline replaceable so another generation tool can be used later.

1. Define scale, axes, and origin. Create an FBX export preset or use another format proven to work, and verify it with a test object in UE5.
2. Create meshes with clean topology, UVs, material slots, collision proxies, and simplified levels of detail where needed. Keep `.blend` source files separate from exported assets.
3. Create a shared skeleton with documented bone hierarchy and reference pose. Check deformation at the shoulder, elbow, wrist, and hip.
4. Animate swimming with and without the ball, treading water, turning, acceleration, passing, shooting, catching, blocking, challenges, exclusions, and goalkeeper movements. Verify transitions and hand-to-ball contact.
5. Use Animation Blueprints, Blend Spaces, and optionally hand IK in UE5. Tune water height, buoyancy, and body movement. Simulation controls possession and contact windows.
6. Document import and reimport. Maintain a list of licenses, sources, and modification rights for all third-party assets.

Placeholders are acceptable for early tests. Label them and make them replaceable. The first complete version requires consistent, functional characters and animations.

## 10. Real-world teams

Team selection should include real water polo teams. A small initial set of national teams is suggested, such as Germany, Hungary, Spain, Italy, Croatia, and Serbia. Verify actual availability, category, and data before inclusion. Club teams can follow later. Both sides can be selected independently, including identical teams with distinguishable cap colors.

- Team data includes a stable ID, display name, category, colors, roster, roles, and gameplay attributes.
- Player attributes include swim speed, stamina, passing, shooting, positioning, defense, and goalkeeping. Label estimates as game-balance values.
- Check rights to names, crests, uniforms, photos, and likenesses. Use real teams only with permissible representations. Use neutral designs or clearly labeled placeholders for unlicensed branding.
- Record the source and date of each dataset. Keep maintained data separate from gameplay logic. Do not present invented rosters as official.

## 11. Menus and interaction

The main menu offers Single Player, Settings, and Quit. A Multiplayer entry may be shown if desired and must clearly indicate that it is not yet available. In single player, select both teams and lineups, set difficulty and controls, and start the match. Pause offers resume, settings, and confirmed exit. The results screen shows goals, period scores, key statistics, and return to menu.

Offer default settings for a complete rule-compliant match. Optionally provide shortened test matches and training situations, clearly labeled as deviations. Save settings locally.

## 12. Implementation stages

1. **Foundation** — UE5 project, version information, folder structure, empty pool, scale, input, and sideline camera. Verify by starting the editor and moving a placeholder character.
2. **Ball and controls** — Swimming movement, possession, passing, shooting, goal detection, and HUD. A training scenario must support reproducible ball actions.
3. **Teams and AI** — Seven versus seven, player switching, formations, marking, and goalkeeper. A semicircle, counterattack, and complete attack must be recognizable in play.
4. **Rules** — Create the rules matrix and implement it systematically. Test clocks, fouls, exclusions, penalties, restarts, and match states. Track outstanding articles visibly.
5. **Content and presentation** — Real team datasets with rights checks, Blender assets, animations, water, menus, and audio. Play a complete match from menu to results.
6. **Acceptance and packaging** — Automated tests, manual playtests, performance profiling, Windows build, and setup instructions. Document defects and remaining rule deviations.

Stages may overlap technically. The goal remains a playable complete product. After each stage, document the source state, tests, and open issues in the project.

## 13. Testing and acceptance criteria

### Automated tests

- Full crossing of the goal line, post contact, no goal on partial crossing, and a ball in flight at clock expiration.
- Changes of possession and all relevant shot-clock resets, pauses, and resumptions.
- Ordinary fouls, exclusions, penalties, re-entry, and personal fouls with both valid and invalid examples.
- Out of bounds, free throws, corner throws, goal throws, neutral throws, timeouts, changes of ends, and match end.
- Cover each rule with article references and boundary cases from the rules matrix. Version test data and expected results.

### Manual playtests

- Select both teams, change lineups, start a match, and play to completion. Test keyboard and gamepad controls.
- Observe switching during attack and defense, passes under pressure, goalkeeper reactions, substitutions, and exclusions.
- Check the camera during counterattacks, near the goal, changes of ends, and set pieces. The ball and active player must remain visible.
- Run repeated matches at different difficulties. Check for deadlocks, unrealistic formations, incorrect whistles, and unfair AI.
- Measure frame rate and CPU/GPU time with 14 active players on documented hardware. The initial assumed target is 60 FPS at 1080p on suitable PC hardware. Record settings and measurements.
- Verify Xbox controller gameplay and menu navigation, disconnect/reconnect behavior, and keyboard/mouse fallback. Test the packaged Windows build independently of the editor and validate Steam release requirements before publication.

### Completion

The first version is complete when a Windows build starts, a full single-player match with real team selection is playable, AI behaves sensibly, and the rules matrix has been fully reviewed. Explicitly list remaining deviations. Deliver the Unreal project, Blender source files, exported assets, license list, test reports, and a short setup and controls guide.

For Steam release readiness, include a tested distributable build and a release checklist. Record any publishing steps awaiting the account owner's action. Track Android as a separate future milestone with touch controls and device-specific tests.

## 14. Instructions for the next AI session

Read this brief first and inspect existing files and installed tools. For an empty project, create a clear structure and begin with stage 1. Make a short task list with verifiable outcomes. Implement in small runnable steps and run available tests. If Unreal Editor or Blender is missing, state the specific limitation and create only components that can actually be verified. Check current official rules before implementing rule enforcement. Document assumptions, sources, commands, and outstanding defects. Ask only for decisions that cannot reasonably be derived from this brief or the existing project.

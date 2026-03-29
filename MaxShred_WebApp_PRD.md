**MAX SHRED**

**Mobile Web App**

Product Requirements Document

*Draft v0.4 (Web App Pivot) \| March 2026*

  ---------- -------------------------------------------------------------
  Program    Athlean MAX Shred (90 Days, 3 Phases)
  Platform   Mobile Device mobile display, standalone (no iPhone companion required)
  Status     Draft v0.4 (Web App Pivot) - open questions resolved
  ---------- -------------------------------------------------------------

**Table of Contents**

**1. Executive Summary**

This document defines the requirements for a standalone mobile web app that guides users through the full 90-day Athlean MAX Shred training program. The app serves as a pocket real-time coach: it knows the current exercise, the rep target, the rest period, and the swap alternative for every interval across all 90 days.

The program spans three phases and ten distinct workout engines. Each engine requires its own execution logic. The app must model all of them faithfully while keeping the mobile UI fast, glanceable, and controllable under physical exertion.

**Core Design Decisions (Confirmed)**

  --------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
  Platform              Mobile-first Web App. Designed for smartphone screens. Progressive Web App (PWA) installation supported.
  Alarm Levels          Four levels (1-4). No 5 Alarm tier in the app.
  Resume                Partial workouts are saved. User is offered resume on next launch.
  HAE Guidance          Watch guides Heavy Ass Exercise sets with a 60-second rest countdown between sets.
  Cues/Feedback               Audio/Vibration cues signal all exercise transitions and rest-period end.
  Swap (Fire Escape)    Always accessible during active intervals. Persists per-slot across rounds.
  Alarm Change          Available mid-workout one level deep (pause overlay). Takes effect next round.
  Exercise Videos       Play by default on active screen. Muted looping clips. Both primary and Fire Escape variants. Day 1 priority: 8 clips (4 primary + 4 Fire Escape).
  Inferno Rep Entry     Manual stepper counter (+/- on watch). User self-reports completed reps after each set.
  Open Reps Engine      Elapsed timer displayed alongside total rep goal. No automated counting.
  Wicked Web (Day 51)   AX-BAND equipment required. No substitute needed.
  Days 85-90            Structure TBD. One open question remains (see Section 12).
  --------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------

**2. Program Overview**

**2.1 Three-Phase Structure**

  ----------- ------------------------------- ------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Phase**   **Name**                        **Days**      **Description**
  1           Mobilization Phase              Days 1-28     Foundation EMOM circuits with descending then ascending rep schemes. Introduces Fire Alarms, Fire Escapes, cardio Fire Drills, and the first Heatwave benchmark.
  2           Incineration Phase              Days 29-56    Heavier compound movements. Anterior/posterior leg splits. Three new circuit variants: Fixed Reps, Open Reps +30%, AMRAP 30 min. HAE prefix becomes standard.
  3           Inferno / Total Inferno Phase   Days 57-84+   Heavy compound lifts ARE the circuit. Inferno sequences 4-5 exercises with 60s rest. Total Inferno flows them with no rest. Ends with the final Burn Out challenge.
  ----------- ------------------------------- ------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------

**2.2 Workout Type Distribution**

  ---------------------------- ---------- -------------- -------------------------------------------------------------------------------------------------
  **Engine**                   **Days**   **Phase(s)**   **Description**
  Mobilization Circuit         12         1              Core EMOM for Phase 1. Descending Reps (Days 1-14), Ascending Reps (Days 15-26).
  Incineration Circuit         12         2              Phase 2 EMOM. Three sub-types: Fixed Reps x5, Open Reps +30%, AMRAP 30 min.
  Inferno Circuit              8          3              Straight-set format, 4-5 heavy compound exercises, 60s rest between each. 4-5 rounds.
  Total Inferno Circuit        7          3              Same as Inferno but exercises flow with no rest. Bench Climbers conditioning closer each round.
  Black Widow Burst            11         1, 2, 3        10 named specialty variants. Unique mechanics per occurrence. See Section 2.4.
  Fire Drill / Burst Classix   3          1              Pure cardio. Time-based intervals. No Fire Alarm system. No Fire Escape swaps.
  Heatwave Challenge           6          1, 2, 3        Scored benchmarks: Burn Down (x3), Burn Up (x1), Burn Out finale (x1). Score history tracked.
  OFF Days                     24         All            Rest and recovery. Displayed on Home and Browse screens.
  ---------------------------- ---------- -------------- -------------------------------------------------------------------------------------------------

**2.3 Heavy Ass Exercise (HAE)**

Many workout days include one or two HAE blocks before the main circuit. HAE is a barbell or dumbbell compound movement performed as 3 straight sets with 60 seconds of rest between sets. Equipment required (barbells, dumbbells).

Watch behavior for HAE days:

1.  App displays the HAE exercise name and set count before launching the main circuit.

2.  User taps Start Set when ready. A 60-second countdown begins immediately after the user taps Done (indicating set completion).

3.  Audio/Vibration cue fires at 60 seconds to signal next set ready.

4.  After all 3 sets complete, app transitions automatically to the main circuit preview.

> *The app cannot enforce HAE rep counts or weights since these are gym-based. The timer is the primary tool here. Weight and rep tracking for HAE is a post-MVP consideration.*

**2.4 Black Widow Burst Variants**

  -------- ------------------ --------- ------------------------------------------------------------------------------------------------------
  **\#**   **Name**           **Day**   **Mechanic**
  I        Trapped            Day 9     Each of 5 exercises to failure or 1 min; plank hold for remainder if failure hit early; 4 rounds
  II       Twisted            Day 16    20-min countdown AMRAP; DBs at 50% of OHP 12RM; 4 exercises repeating
  III      Tough It           Day 31    3 phases; each phase: 4 exercises x30s + 60-rep burn-out; 3 rounds per phase
  IV       Once Bitten        Day 38    20 reps of 4 exercises in 60s; 5 rounds; 4 misses (bites) ends the workout
  V        A-Track-Nophobia   Day 45    Push-ups to failure then sprint variations; track or open space required
  VI       Wicked Web         Day 51    AX-BAND bands required; 5 rounds of complex superset pairs
  VII      8 Legged           Day 53    8 exercises x 8 reps x 8 rounds
  VIII     Tangled            Day 58    Jump-rope focused; 6 rounds of progressive leg and jumping variations
  IX       Creep              Day 65    3 rounds of floor-based movements: Spider Man Push-Ups, Sliding Ab Push, Wall Walks, Creeping Lunges
  X        Hourglass          Day 72    Timed rep sets: 50/25/5 scheme; varying rest intervals; 5 exercise pairs
  -------- ------------------ --------- ------------------------------------------------------------------------------------------------------

**2.5 Heatwave Challenge Days**

  --------- ------------------------ ------------- -------------------------------------------------------------------------------------------------------
  **Day**   **Name**                 **Timing**    **Notes**
  Day 27    Burn Down                Phase 1 end   Initial benchmark. 2 exercise pairs x 5 heat waves. Timed. Score tiers: Basix/Solid/Pro/Elite/Xtreme.
  Day 50    Burn Down Retest         Phase 2 mid   Identical to Day 27. Compare score.
  Day 54    Burn Up                  Phase 2 end   New variation. Higher heat index targets. Own scoring.
  Day 78    Burn Down Final Retest   Phase 3 mid   Third Burn Down. Track total improvement arc.
  Day 83    Burn Out!                Phase 3 end   Final challenge. Score determines readiness for next program.
  --------- ------------------------ ------------- -------------------------------------------------------------------------------------------------------

Previous scores are stored and displayed as a reference target on all retest and follow-up challenge days.

**3. The Fire Alarm System**

**3.1 Overview**

The Fire Alarm system is the program\'s difficulty scaling mechanism. It applies to all EMOM-style circuits and determines reps per round, rest duration, and whether Fire Escape alternatives are in play. It is a persistent global setting that the user owns and controls.

> **DECIDED: The app implements Alarms 1-4. There is no 5th alarm level in the app.**

**3.2 Alarm Levels**

  ----------- ----------------------------------------------------------- ------------------ -------------------------- -----------------
  **Alarm**   **Description**                                             **Rest / Round**   **Rounds**                 **Fire Escape**
  1           Entry. Fire Escape exercises used for the entire workout.   60s                5                          Mandatory
  2           Regular exercises. Drop to Fire Escape when needed.         60s                5                          As needed
  3           Regular exercises. Drop to Fire Escape when needed.         30s                5                          As needed
  4           Regular exercises for the full workout. No drop-downs.      None               8 (Mob.) / 5 (Inc./Inf.)   Not permitted
  ----------- ----------------------------------------------------------- ------------------ -------------------------- -----------------

> *Rep targets per round are phase- and circuit-specific. See Appendix A for the full reference.*

**3.3 Alarm Progression Guidance**

After completing a full session without pulling any Fire Escape, the post-workout screen surfaces a suggestion to move up one alarm level. This is a suggestion only. The user confirms the change manually.

**3.4 Mid-Workout Alarm Change**

Accessible from the pause overlay or a gear icon on the active screen. Changing alarm level takes effect at the start of the next round. The current round runs at the level it started.

> **DECIDED: Mid-workout alarm change is available in all engine types.**

**4. The Fire Escape (Swap Out) System**

**4.1 Overview**

Every exercise in the EMOM circuits has a paired Fire Escape: an easier regression of the same movement pattern. The Fire Escape is available at Alarms 1-3. Some conditioning slots have no Fire Escape (noted in source as \"No Fire Escape!\") and are treated as null in the data model.

**4.2 Swap Controls**

> **DECIDED: SWAP button is always visible during an active exercise interval. It toggles between the primary exercise and the Fire Escape version for that slot.**

-   Tapping SWAP immediately switches to the Fire Escape version for the remainder of the current interval.

-   The swap persists across future rounds for that slot unless the user taps SWAP again to return.

-   A clear visual indicator (label change + color badge) shows when a slot is running on its Fire Escape.

-   Swap state is independent per slot. Swapping exercise B does not affect A, C, or D.

-   All swap states reset to primary at the start of each new workout session.

**4.3 The "Once Bitten" Penalty Mechanic**

Used specifically during "Once Bitten" Black Widow parameters (Month 2). This functions as a mandatory penalty system similar to the Fire Escape, but with forced permanence and a fail-out condition.

-   If a user fails to hit the required rep target (e.g., 20 reps) within the 60-second timer for a given exercise, they are considered "Bitten."
-   **Penalty Substitution:** For all remaining rounds of that specific exercise slot, the primary exercise is permanently substituted with a designated, easier penalty exercise. The user cannot swap back.
-   **Knock-out Condition:** If the user accumulates 4 bites total across the workout (meaning all 4 exercise slots have been permanently swapped to their penalty versions), the workout immediately ends.

**5. Mobile Web App Architecture**

**5.1 Platform and Target Hardware**

> **DECIDED: Primary target: Modern Smartphone Browsers (iOS Safari, Android Chrome). All layout decisions prioritize portrait mobile display (approx 390x844px). Progressive Web App (PWA) installation should be supported to allow adding to the Home Screen.**

This is a fully standalone web app. All program data, progress state, and settings are stored locally in the browser using standard Web APIs (`localStorage` or `IndexedDB`). The provided `stitch_shred_screens` HTML/CSS should be used as directional UI inspiration.

**5.2 Workout Resume**

> **DECIDED: Partial workouts are saved. If a user closes the browser mid-workout, on next launch the app detects the incomplete session in local storage and offers a choice: Resume or Start Fresh. Resume picks up at the beginning of the round in progress (not mid-interval).**

-   Resume restores: current round number, alarm level, all per-slot swap states.

**5.3 Haptic Feedback**

> **DECIDED: Audio/Vibration cues are used for all workout transitions. This allows eyes-up training without watching the screen.**

  ------------------------------------------------ ----------------------------
  **Event**                                        **Haptic Pattern**
  Exercise interval ending in 3 seconds            Single short tap (warning)
  Exercise interval end / next exercise starting   Double tap
  Rest period ending in 3 seconds                  Single short tap (warning)
  Rest period end / ready to go                    Long press tap (strong)
  HAE set complete, rest starting                  Double tap
  HAE rest complete, next set ready                Long press tap (strong)
  Workout complete                                 Triple tap
  ------------------------------------------------ ----------------------------

> *Haptic patterns should be validated on device. The distinctions between single, double, and long-press taps are perceptible in a workout context but should be tested under physical exertion.*

**5.4 Navigation Structure**

  ------------------ ------------------------------------- -------------------------------------------------------------------------
  **Screen**         **Access**                            **Purpose**
  Home               Root                                  Today\'s workout or rest day. Alarm badge. Start Workout. Browse.
  Browse             From Home                             All 90 days in a scrollable list. Tap any day to preview.
  Workout Preview    From Home or Browse                   Day summary, alarm selection, exercise list. Start button.
  HAE Block          From Preview (if HAE day)             Guided HAE sets with 60s rest countdown. Auto-advances to main circuit.
  Active Workout     From Preview or HAE Block             Full-screen execution. Timer, exercise, reps, SWAP, PAUSE. Gear icon.
  Workout Settings   From Active (one deep)                Alarm level change. Applies next round.
  Workout Complete   After Active                          Duration, HR summary, completion. Save to Health.
  Resume Prompt      On launch if partial workout exists   Resume or Start Fresh choice screen.
  ------------------ ------------------------------------- -------------------------------------------------------------------------

**6. Active Workout Screen Design**

All active screens are optimized for a sweating, moving user on a mobile display (e.g. 390x844 px portrait). Large touch targets, high-contrast text, and minimal chrome. The hierarchy of visual priority: timer \> rep target \> exercise name \> controls.

**6.1 EMOM Circuit Screen**

Used for Mobilization and Incineration Circuit days. Each exercise gets a 60-second slot.

  -------------------------- ------------------------------------ ----------------------------------------------------------------------
  **Element**                **Position**                         **Purpose**
  Countdown ring + seconds   Top center, dominant                 Seconds remaining in the current 60s slot
  Target reps                Below ring, very large text          Reps to hit this round. Changes each round on Mobilization circuits.
  Exercise name              Below reps, large                    Current exercise (or Fire Escape name when swapped)
  Round indicator            Below name, small                    e.g., \'Round 3 of 5\'
  Muscle group badge         Color chip beside name               CONDITIONING / PUSH / LEGS / PULL
  Fire Escape indicator      Beside exercise name                 Label shown when slot is on Fire Escape version
  Exercise loop video        Compact tile (30-40% screen width)   Plays by default. Muted loop. Stays visible full interval.
  Heart rate                 Small corner readout                 Live BPM, updated every 5s
  SWAP                       Bottom-left, large tap target        Toggle primary / Fire Escape for this slot
  PAUSE                      Bottom-right                         Opens pause overlay. Freezes all timers.
  -------------------------- ------------------------------------ ----------------------------------------------------------------------

**6.2 Rest Period Screen**

-   Large centered rest countdown timer

-   \'Coming up: \[exercise name\] - \[reps\] reps\'

-   Audio/Vibration cue fires 3 seconds before rest ends (warning), then strong tap at 0

-   Tapping anywhere after a 3-second lock skips remaining rest (no confirmation needed)

**6.3 Pause Overlay**

-   RESUME button (large, primary)

-   End Workout (smaller, tap-and-hold 2 seconds to confirm - prevents accidental exits)

-   Alarm Level quick-change (stepper showing 1-4, current highlighted)

-   Label: \'Alarm change takes effect on next round\'

**6.4 HAE Set Screen**

Shown before the main circuit on HAE days. Guides the user through 3 straight sets.

-   Exercise name displayed prominently

-   Set counter: \'Set 1 of 3\'

-   DONE button (user taps when set is complete)

-   On DONE: 60-second rest countdown starts immediately with audio/vibration double-tap

-   Strong audio/vibration at rest end; screen advances to next set or to circuit preview

-   No rep or weight tracking in MVP (post-MVP consideration)

**6.5 Inferno Circuit Screen**

Used for Inferno Circuit days (Phase 3). These are heavy compound movements performed as straight sets, not EMOM.

> **DECIDED: Rep counting for Inferno exercises uses a manual stepper counter. After tapping to start the set, the user taps plus or minus to log how many reps they completed. Tapping Done confirms and starts the 60-second rest.**

-   Screen shows: exercise name, round indicator (e.g., \'Round 2 of 5\'), +/- stepper, Done button

-   After Done: 60-second rest countdown with audio/vibration warnings

-   Exercise reference video plays by default on the exercise screen

-   Strong audio/vibration at rest end; screen advances to next exercise

> *Since Inferno exercises use gym equipment (dumbbells, barbells), the app cannot verify counts. The stepper is for personal tracking and workout history, not for enforcement.*

**6.6 Total Inferno Circuit Screen**

Same as Inferno but no rest between exercises. After Done on each exercise, the next immediately begins. The conditioning closer (Bench Climbers) runs for a fixed duration at the end of each round before the full-round rest (if any).

-   Flow: Exercise 1 Done -\> Exercise 2 Done -\> \... -\> Bench Climbers timer -\> Round rest -\> Repeat

-   Haptic double-tap on each Done to signal transition to next exercise

-   Bench Climbers screen shows a countdown (up to 120 seconds in final weeks)

**6.7 AMRAP Screen (30 Min)**

-   Primary countdown timer: 30:00 counting down, always visible at top

-   Round counter increments as user completes each pass through the circuit

-   Exercise slots display with Done buttons (same as Inferno, no automatic counting)

-   Final screen on timer expiry: total rounds completed

**6.8 Open Reps Screen (+30%)**

> **DECIDED: Elapsed timer running alongside the total rep goal. No automated counting. User sees how long they have been working and what the total goal is, and self-manages pacing. Crucially, the conditioning component runs asynchronously.**

-   **Dual-Timer UX:** The screen must display two distinct running clocks:
    1.  **Global Elapsed Timer:** Always running, tracking the total workout duration.
    2.  **Conditioning Target Timer:** A 10-minute countdown clock specifically for the required conditioning movements (e.g., Mountain Climbers). The user manually starts and pauses this timer when they switch between strength sets and conditioning "breaks."
-   Screen shows: active strength exercise name, total rep goals for this alarm level, and the dual-timer interface.
-   User completes reps in a free-form manner, managing their own splits between strength requirements and closing out the 10-minute conditioning bank.

**7. Exercise Reference Videos**

**7.1 Default Playback**

> **DECIDED: Exercise reference videos play by default whenever an exercise is displayed on the active workout screen. They loop continuously for the full duration of the interval. They are muted. No user action required to start them.**

**7.2 Layout on mobile display Screen**

The mobile screen must fit: ring/timer, rep count, exercise name, round label, video, heart rate, SWAP, and PAUSE. The compact inset tile approach is the chosen layout direction:

-   A video tile occupying roughly 30-35% of screen width is positioned beside or below the exercise name.

-   Text elements (timer, reps, name) maintain full legibility regardless of video content.

-   On the Inferno stepper screen (less time-critical), the video tile can be proportionally larger.

**7.3 Video Asset Priority**

> **DECIDED: Day 1 is the first production batch: 8 clips total (4 primary exercises + 4 Fire Escape alternatives). This covers the full Day 1 Mobilization Circuit.**

Day 1 exercises requiring clips:

  ------------- ------------------------- --------------
  **Type**      **Exercise**              **Slot**
  Primary       Bench Overs               Conditioning
  Fire Escape   Low Bench Taps            Conditioning
  Primary       Bench Dips on Heels       Push
  Fire Escape   Bench Dips Feet Flat      Push
  Primary       High Hip Bucks            Legs
  Fire Escape   Marching High Hip Bucks   Legs
  Primary       Hanging Scap Pulls        Pull
  Fire Escape   Seated Scap Pushups       Pull
  ------------- ------------------------- --------------

**7.4 Technical Specifications**

  ------------------ ------------------------------------------------------ --------------------------------------------------
  **Property**       **Spec**                                               **Notes**
  Format             H.264 or HEVC (H.265)                                  HEVC preferred for smaller files on Series 4+
  Resolution         272 x 340 px minimum; 396 x 484 for Series 7+ native   Match mobile display; crop from 16:9 source
  Duration           8-15 seconds per loop                                  One full rep cycle; short enough for small files
  Frame Rate         30 fps                                                 
  Target File Size   Under 2 MB per clip                                    Critical for on-device local storage
  Audio              None                                                   Muted; no audio track required
  Color Space        sRGB                                                   
  Container          .mov or .mp4                                           Both supported by web application AVPlayer
  ------------------ ------------------------------------------------------ --------------------------------------------------

**7.5 Asset Pipeline**

Videos are a future addition and will not block the MVP. The data model includes an optional videoFileName on each Exercise. Until an asset is present, the tile shows an abbreviated exercise name placeholder.

5.  Export the walkthrough video for the relevant day.

6.  Identify the demonstration timestamp for the target exercise.

7.  Trim to an 8-15 second loop showing one clean rep cycle.

8.  Export at spec above (no audio, sRGB, H.264/HEVC).

9.  Name file to match Exercise ID in the data model (e.g., bench\_overs.mp4).

10. Compress with HandBrake or ffmpeg, target under 2 MB.

> *Source footage is 16:9 widescreen. When cropping to near-square for the watch tile, frame the most diagnostic part of the movement. Lower-body: center on hips and legs. Push movements: include upper body and arm path.*

**8. Persistence & Logging**

**8.1 Workout Logging**

Every completed or partial session is saved locally in the browser (`localStorage` or `IndexedDB`). Required data:

-   Start and end time

-   Duration (active vs paused)

-   Workout engine type

-   Completed rounds and rep outputs (where applicable)

**8.2 State Persistence Requirements**

-   **Alarm Level:** Global setting saved locally.
-   **Day Progress:** Last completed day must be saved so the app can suggest the next appropriate workout upon launch.
-   **Challenge Scores:** Scores from Burn Down / Burn Up challenges must be retained locally to display as benchmarks during re-test days.

**8.3 Data Export (Optional/Future)**

-   Since data is confined to the browser, a feature to export workout history (JSON/CSV) should be considered for users who wish to back up their progress.

**9. Progress Tracking and Persistence**

**9.1 Day Memory and Next-Workout Suggestion**

The app remembers the last completed day and defaults the Home screen to the next sequential day. If days are skipped, the app advances by calendar position, not strictly by completion. The Browse screen is always available for manual navigation.

**9.2 Completion State**

-   Each day: Not Started, Partial (saved resume point), or Completed

-   Completed days are checked off in the Browse screen

-   App does not enforce sequential completion

**9.3 Alarm Level Persistence**

The current alarm level is a global setting stored locally on the watch. Mid-workout changes update it immediately and it persists for future sessions.

**9.4 Heatwave Score History**

Completion time and score tier are stored for each Heatwave Challenge. Subsequent challenge days (Burn Down retests, Burn Out) display the previous relevant score as a reference target.

**9.5 Partial Workout State**

> **DECIDED: Partial workouts save: current round number, current exercise index within that round, alarm level, and per-slot swap states. On resume, the workout restarts at the beginning of the interrupted round (not mid-interval).**

**10. Data Model**

**10.1 Core Entities**

**WorkoutDay**

  ---------------- ----------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Field**        **Type**          **Notes**
  dayNumber        Int               1-90
  phase            Enum              mobilization \| incineration \| inferno
  isOff            Bool              True = rest day, no workout content
  engineType       Enum              emomDescending \| emomAscending \| incinerationFixed \| incinerationOpenReps \| incinerationAMRAP \| inferno \| totalInferno \| burstClassix \| blackWidow \| heatwave
  haeBlocks        \[HAEBlock\]      Array of 0, 1, or 2 heavy compound lift prefixes
  circuit          Circuit?          EMOM circuit definition (Mobilization and Incineration days)
  infernoCircuit   InfernoCircuit?   Phase 3 structure (Inferno and Total Inferno days)
  specialWorkout   SpecialWorkout?   Black Widow Burst, Heatwave, Fire Drill definitions
  ---------------- ----------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**HAEBlock**

  ------------------------ ---------- ----------------------------------------------------
  **Field**                **Type**   **Notes**
  exercise                 Exercise   The compound lift (e.g., BB Deadlifts)
  sets                     Int        Always 3
  restBetweenSetsSeconds   Int        Always 60
  muscleGroup              String     Chest / Legs / Back / Shoulders / Biceps / Triceps
  ------------------------ ---------- ----------------------------------------------------

**Circuit (EMOM)**

  ----------- ----------------- ------------------------------------------------------
  **Field**   **Type**          **Notes**
  slots       \[CircuitSlot\]   Ordered array of exercise slots for one pass through
  alarmData   \[AlarmConfig\]   One AlarmConfig per alarm level (1-4)
  ----------- ----------------- ------------------------------------------------------

**CircuitSlot**

  ----------------- ----------- -----------------------------------------------------------------------
  **Field**         **Type**    **Notes**
  slotType          Enum        conditioning \| push \| legs \| pull \| posteriorLegs \| anteriorLegs
  exercise          Exercise    Primary exercise for this slot
  fireEscape        Exercise?   Swap-out alternative. Null if no Fire Escape for this slot.
  durationSeconds   Int         60 for strength slots; 30 for conditioning inserts in Incineration
  ----------------- ----------- -----------------------------------------------------------------------

**Exercise**

  --------------- ---------- ----------------------------------------------------------------------------
  **Field**       **Type**   **Notes**
  id              String     Unique snake\_case key, e.g. prisoner\_squats
  name            String     Display name, e.g. Prisoner Squats
  muscleGroup     String     CONDITIONING / PUSH / LEGS / PULL
  videoFileName   String?    Optional. Asset name for reference loop video. Nil until clip is produced.
  --------------- ---------- ----------------------------------------------------------------------------

**AlarmConfig**

  ----------------------- ---------- -----------------------------------------------------------------------------------
  **Field**               **Type**   **Notes**
  alarmLevel              Int        1-4
  repsPerRound            \[Int\]    One value per round in sequence order. Length equals totalRounds.
  totalRounds             Int        5 for Alarms 1-3 (Mobilization); 8 for Alarm 4 (Mobilization); 5 for Incineration
  restAfterRoundSeconds   Int        60 (Alarms 1-2), 30 (Alarm 3), 0 (Alarm 4)
  useFireEscapeAlways     Bool       True for Alarm 1 only
  ----------------------- ---------- -----------------------------------------------------------------------------------

**InfernoCircuit**

  ----------------------------- ----------------- -----------------------------------------------------------------
  **Field**                     **Type**          **Notes**
  exercises                     \[InfernoSlot\]   Ordered list of 4-5 compound exercises with their alarm configs
  rounds                        Int               4 or 5 depending on the week
  restBetweenExercisesSeconds   Int               60 for Inferno; 0 for Total Inferno
  conditioningCloser            Exercise?         Total Inferno only: Bench Climbers at end of each round
  conditioningDurationSeconds   Int               Duration of the closer. Up to 120s in final weeks. 0 if null.
  ----------------------------- ----------------- -----------------------------------------------------------------

**11. MVP Scope and Build Phasing**

**11.1 MVP: Day 1 Proof of Concept**

Proves the core EMOM engine on real hardware. Everything else is blocked behind this.

-   Home screen: Day 1 suggestion + alarm level selector (1-4)

-   Workout Preview for Day 1 with exercise list

-   Active Workout: Mobilization Circuit Descending Reps engine

-   60-second countdown per exercise with audio/vibration warnings at 3s and 0s

-   Target reps per round driven by alarm level

-   SWAP button toggling primary and Fire Escape, persisting across rounds

-   Round tracker (\'Round X of Y\')

-   Rest period countdown with haptics

-   PAUSE overlay with Resume, End Workout (tap-and-hold), alarm quick-change

-   Resume prompt on re-launch if workout was interrupted

-   Workout Complete screen with duration

-   Workout completion data saved to local storage

-   Alarm level persisted to local storage

-   Exercise reference video tile (placeholder graphic until Day 1 clips are ready)

**11.2 Build Phase 2: Full Month 1**

-   All 28 days encoded in data model

-   Browse screen with full list, look-ahead, and completion indicators

-   Day memory and next-workout auto-suggestion

-   Ascending Reps variant of Mobilization Circuit

-   HAE block screen with guided set/rest countdown and haptics

-   Fire Drill / Burst Classix engine (time-based cardio intervals)

-   Black Widow Burst I (Trapped) and II (Twisted)

-   Heatwave Challenge engine: Burn Down with score tiers and history

-   Post-workout duration and summary metrics

-   Alarm progression suggestion on post-workout screen

-   Day 1 exercise videos live (8 clips)

**11.3 Build Phase 3: Full Month 2 (Incineration)**

-   All Days 29-56 encoded

-   Incineration Circuit: Fixed Reps x5 engine

-   Incineration Circuit: Open Reps +30% engine (elapsed timer + rep goal)

-   Incineration Circuit: AMRAP 30 Min engine (countdown + round counter)

-   Black Widow Burst III through VII (Tough It, Once Bitten, A-Track-Nophobia, Wicked Web, 8 Legged)

-   Heatwave Challenge Burn Down Retest and Burn Up variants with score comparison

-   Video tile infrastructure live (loads clips for any exercise that has an asset)

**11.4 Build Phase 4: Full Month 3 (Inferno)**

-   All Days 57-84+ encoded

-   Inferno Circuit engine: straight sets with manual stepper + 60s rest

-   Total Inferno Circuit engine: no rest between exercises, conditioning closer

-   Black Widow Burst VIII through X (Tangled, Creep, Hourglass)

-   Final Heatwave Challenge Burn Out with final score display

-   Full workout history and streak tracking

-   Complete video library (all available clips integrated)

**12. Open Questions**

All major product decisions are resolved. One question remains:

  -------- ------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **\#**   **Topic**    **Question**
  Q1       Days 85-90   The program formally concludes around Day 83-84. Do Days 85-90 exist as structured workout days, or are they a buffer/transition period? If there are formal workouts, what are they? This affects whether the 90-day map is complete as written.
  -------- ------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**13. Appendix A: Alarm Rep Reference by Phase**

Rep sequences are listed in round order. All exercise slots in a given round share the same target.

**Phase 1: Mobilization Descending Reps (Early Weeks, Days 1-13)**

  ----------- --------------------------------------- ------------ ----------
  **Alarm**   **Reps Per Round**                      **Rounds**   **Rest**
  1           10 / 10 / 10 / 10 / 10                  5            60s
  2           20 / 15 / 15 / 10 / 10                  5            60s
  3           20 / 20 / 20 / 15 / 15                  5            30s
  4           30 / 30 / 30 / 25 / 25 / 20 / 20 / 15   8            None
  ----------- --------------------------------------- ------------ ----------

**Phase 1: Mobilization Ascending Reps (Early Ascending Weeks, Days 15-20)**

  ----------- --------------------------------------- ------------ ----------
  **Alarm**   **Reps Per Round**                      **Rounds**   **Rest**
  1           10 / 10 / 10 / 10 / 10                  5            60s
  2           10 / 10 / 15 / 15 / 20                  5            60s
  3           15 / 15 / 20 / 20 / 20                  5            30s
  4           15 / 20 / 20 / 25 / 25 / 30 / 30 / 30   8            None
  ----------- --------------------------------------- ------------ ----------

> *Ascending rep sequences increase week-over-week through Phase 1. Per-day encoding in the data model is required rather than a single shared table.*

**Phase 2: Incineration Fixed Reps (Days 29-35)**

  ----------- ------------------------------- ------------ ----------
  **Alarm**   **Rep Target**                  **Rounds**   **Rest**
  1           12 reps per strength exercise   5            2 min
  2           15 reps per strength exercise   5            1:30
  3           20 reps per strength exercise   5            1:30
  4           25 reps per strength exercise   5            1 min
  ----------- ------------------------------- ------------ ----------

**Phase 2: Incineration Open Reps +30% (Days 36-41)**

  ----------- -------------------------------------- ------------ ----------- ---------------------------------
  **Alarm**   **Total Rep Goal**                     **Rounds**   **Rest**    **Time Reference**
  1           80 reps total per strength exercise    N/A          As needed   Optional time goal: under 27:30
  2           100 reps total per strength exercise   N/A          As needed   Optional: under 25:00
  3           130 reps total per strength exercise   N/A          As needed   Optional: under 25:00
  4           160 reps total per strength exercise   N/A          As needed   Optional: under 22:30
  ----------- -------------------------------------- ------------ ----------- ---------------------------------

**Phase 2: Incineration AMRAP 30 Min (Days 43-48)**

  ----------- ---------------------------------------- -------------- -----------
  **Alarm**   **Reps Per Pass**                        **Duration**   **Rest**
  1           12 reps per strength exercise per pass   30 min fixed   As needed
  2           15 reps per strength exercise per pass   30 min fixed   As needed
  3           20 reps per strength exercise per pass   30 min fixed   As needed
  4           25 reps per strength exercise per pass   30 min fixed   As needed
  ----------- ---------------------------------------- -------------- -----------

**14. Appendix B: Complete 90-Day Workout Map**

  --------- -------------- ------------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------
  **Day**   **Phase**      **Workout Type**                                                               **Key Exercises / Notes**
  1         Mobilization   Mobilization Circuit I (Descending Reps)                                       Bench Overs, Bench Dips on Heels, High Hip Bucks, Hanging Scap Pulls
  2         Mobilization   Burst Classix I: 3rd Degree Burn                                               Jump Rope: Slow Burn, Flash Burn, Rug Burn
  3         Mobilization   OFF                                                                            
  4         Mobilization   Mobilization Circuit II (Descending Reps)                                      High Knees, Power Pushaways, Hindu Squat Throughs, Inverted Chin Curls
  5         Mobilization   Fire Drill I (Jump)                                                            4 groups with line drills
  6         Mobilization   Mobilization Circuit III (Descending Reps)                                     Skater Hops, Pushups, Prisoner Squats, Inverted Rows
  7         Mobilization   OFF                                                                            
  8         Mobilization   Mobilization Circuit IV (Descending Reps) + HAE: DB Incline Bench Press x3     Bench Overs, Bench Dips on Heels, High Hip Bucks, Hanging Scap Pulls
  9         Mobilization   Black Widow Burst I: Trapped                                                   Push-ups to failure, DB Renegade Rows, Twisted Pistons, Floor Jacks, Man-Makers
  10        Mobilization   OFF                                                                            
  11        Mobilization   Mobilization Circuit V (Descending Reps) + HAE: BB Deadlifts x3                High Knees, Power Pushaways, Hindu Squat Throughs, Inverted Chin Curls
  12        Mobilization   Fire Drill II (Run)                                                            50/25-yard sprints and shuttle runs
  13        Mobilization   Mobilization Circuit VI (Descending Reps) + HAE: DB Straight Bar Curls x3      Skater Hops, Pushups, Prisoner Squats, Inverted Rows
  14        Mobilization   OFF                                                                            
  15        Mobilization   Mobilization Circuit VII (Ascending Reps) + HAE: OHP x3                        High Bench Taps, Bench Dips on Heels, High Hip Bucks, Hanging Scap Pulls
  16        Mobilization   Black Widow Burst II: Twisted                                                  DB Front Squat, Ninja Jump Outs, DB OHP, Skier Hit-Its (20-min AMRAP)
  17        Mobilization   OFF                                                                            
  18        Mobilization   Mobilization Circuit VIII (Ascending Reps) + HAE: BB Squats x3                 Jump Rope, Power Pushaways, Hindu Squat Throughs, Inverted Chin Curls
  19        Mobilization   Fire Drill III (Juke/Box Drills)                                               Box drill variations, carioca, shuffle, backpedal
  20        Mobilization   Mobilization Circuit IX (Ascending Reps) + HAE: DB High Pulls x3               Rocket Jumps, Pushups, Prisoner Squats, Inverted Rows
  21        Mobilization   OFF                                                                            
  22        Mobilization   Mobilization Circuit X (Ascending Reps) + HAE: DB Lying Tricep Extensions x3   High Bench Taps, Bench Dips on Heels, High Hip Bucks, Hanging Scap Pulls
  23        Mobilization   OFF                                                                            
  24        Mobilization   Mobilization Circuit XI (Ascending Reps) + HAE: DB Bulgarian Split Squats x3   Jump Rope, Power Pushaways, Hindu Squat Throughs, Inverted Chin Curls
  25        Mobilization   OFF                                                                            
  26        Mobilization   Mobilization Circuit XII (Ascending Reps) + HAE: Underhand BB Rows x3          Rocket Jumps, Pushups, Prisoner Squats, Inverted Rows
  27        Mobilization   Heatwave Challenge: Burn Down                                                  Rocket Jumps + Pushups, Split Squat Jumps + Inverted Rows; 5 heat waves each pair
  28        Mobilization   OFF                                                                            
  29        Incineration   Incineration Circuit I (Fixed Reps x5) + 2 HAE                                 Mountain Climbers + Anterior legs x2: Prisoner Squats, Hindu Squat Throughs
  30        Incineration   Incineration Circuit II (Fixed Reps x5) + 2 HAE                                KB Swings + Pull x3: Inverted Rows, Inverted Chin Curls, Hanging Scap Pulls
  31        Incineration   Black Widow Burst III: Tough It                                                3 phases; each: 4 exercises x30s + 60-rep burn-out; 3 rounds per phase
  32        Incineration   OFF                                                                            
  33        Incineration   Incineration Circuit III (Fixed Reps x5) + 2 HAE                               Rocket Jumps + Push x3: Pushups, Power Pushaways, Bench Dips on Heels
  34        Incineration   Incineration Circuit IV (Fixed Reps x5) + 2 HAE                                Jump Rope + Posterior legs x2: High Hip Bucks, Sprinter Lunge Leaps
  35        Incineration   OFF                                                                            
  36        Incineration   Incineration Circuit V (Open Reps +30%) + 2 HAE                                Mountain Climbers 10 min + Anterior legs x2
  37        Incineration   Incineration Circuit VI (Open Reps +30%) + 2 HAE                               KB Swings 10 min + Pull x3
  38        Incineration   Black Widow Burst IV: Once Bitten                                              20 reps of 4 exercises in 60s, 5 rounds; 4 misses = done
  39        Incineration   OFF                                                                            
  40        Incineration   Incineration Circuit VII (Open Reps +30%) + 2 HAE                              Rocket Jumps 10 min + Push x3
  41        Incineration   Incineration Circuit VIII (Open Reps +30%) + 2 HAE                             Jump Rope 10 min + Posterior legs x2
  42        Incineration   OFF                                                                            
  43        Incineration   Incineration Circuit IX (AMRAP 30 Min) + 2 HAE                                 Mountain Climbers + Anterior legs x2
  44        Incineration   Incineration Circuit X (AMRAP 30 Min) + 2 HAE                                  KB Swings + Pull x3
  45        Incineration   Black Widow Burst V: A-Track-Nophobia                                          Push-ups to failure; sprint variations
  46        Incineration   OFF                                                                            
  47        Incineration   Incineration Circuit XI (AMRAP 30 Min) + 2 HAE                                 Rocket Jumps + Push x3 (Chest, Shoulders, Triceps)
  48        Incineration   Incineration Circuit XII (AMRAP 30 Min) + 2 HAE                                Jump Rope + Posterior legs x2
  49        Incineration   OFF                                                                            
  50        Incineration   Heatwave Challenge: Burn Down Retest                                           Repeat Day 27; aim to beat previous time
  51        Incineration   Black Widow Burst VI: Wicked Web                                               AX-BAND; 5 rounds of complex superset pairs
  52        Incineration   OFF                                                                            
  53        Incineration   Black Widow Burst VII: 8 Legged                                                8 exercises x 8 reps x 8 rounds
  54        Incineration   Heatwave Challenge: Burn Up                                                    New variation with higher heat index targets
  55        Incineration   OFF                                                                            
  56        Incineration   OFF                                                                            
  57        Inferno        Inferno Circuit I (x5 Rounds)                                                  DB Incline Bench, BB Deadlifts, DB Straight Bar Curls, DB Swings; 60s rest between exercises
  58        Inferno        Black Widow Burst VIII: Tangled                                                Jump-rope focused; 6 rounds of progressive leg and jumping variations
  59        Inferno        OFF                                                                            
  60        Inferno        Inferno Circuit II (x5 Rounds)                                                 DB OHP, BB Squats, DB High Pulls, DB Swings
  61        Inferno        OFF                                                                            
  62        Inferno        Inferno Circuit III (x5 Rounds)                                                DB Lying Tricep Extension, DB Bulgarian Split Squats, Underhand BB Rows, DB Swings
  63        Inferno        OFF                                                                            
  64        Inferno        Inferno Circuit IV (x4 Rounds)                                                 DB Incline Bench, BB Deadlifts, DB Straight Bar Curls, DB Swings
  65        Inferno        Black Widow Burst IX: Creep                                                    3 rounds: Spider Man Push-Ups, Sliding Ab Push, Wall Walks, Creeping Lunges
  66        Inferno        OFF                                                                            
  67        Inferno        Inferno Circuit V (x4 Rounds)                                                  DB OHP, BB Squats, DB High Pulls, DB Swings
  68        Inferno        OFF                                                                            
  69        Inferno        Inferno Circuit VI (x5 Rounds)                                                 DB Lying Tricep Extension, DB Bulgarian Split Squats, Underhand BB Rows, DB Swings
  70        Inferno        OFF                                                                            
  71        Inferno        Total Inferno Circuit I (x5 Rounds)                                            DB Incline Bench, DB Forward Step-Ups, DB Straight Bar Curls, BB Deadlifts, Bench Climbers (no rest between)
  72        Inferno        Black Widow Burst X: Hourglass                                                 Timed sets: 50/25/5 rep scheme; varying rest; 5 exercise pairs
  73        Inferno        OFF                                                                            
  74        Inferno        Total Inferno Circuit II (x5 Rounds)                                           DB OHP, BB Squats, DB High Pulls, DB Frog Glute Press, Bench Climbers
  75        Inferno        OFF                                                                            
  76        Inferno        Total Inferno Circuit III (x5 Rounds)                                          DB Lying Tricep Extension, DB Bulgarian Split Squats, Underhand BB Rows, BB Stiff Legged Deadlifts, Bench Climbers
  77        Inferno        OFF                                                                            
  78        Inferno        Heatwave Challenge: Burn Down Final Retest                                     Beat all previous Burn Down scores
  79        Inferno        Total Inferno Circuit IV (x4 Rounds)                                           DB Incline Bench, DB Forward Step-Ups, DB Straight Bar Curls, BB Deadlifts, Bench Climbers x2 min
  80        Inferno        OFF                                                                            
  81        Inferno        Total Inferno Circuit V (x4 Rounds)                                            DB Lying Tricep Extension, DB Bulgarian Split Squats, Underhand BB Rows, BB Stiff Legged Deadlifts, Bench Climbers x2 min
  82        Inferno        OFF                                                                            
  83        Inferno        Heatwave Challenge: Burn Out! (Final)                                          Ultimate benchmark; score determines readiness for next program
  84        Inferno        OFF / Program End                                                              Transition to next program
  85-90     Inferno        TBD                                                                            Structure to be confirmed
  --------- -------------- ------------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------

*End of document.*

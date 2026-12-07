# Quaddle Curriculum: Outline (draft)

**Status:** Draft outline for review (Kai, 2026-12-06). No lessons written yet.
**Audience:** beginners; students in grades 3–8 and their educators.
**Based on:** the Bittle X Web Block Coding Curriculum in this repo, plus Quaddle's new features.

## Decisions so far (Kai, 2026-12-06)

| Question | Decision |
|---|---|
| Baseline robot | **Quaddle Buddy**: Learn & Replay and voice AI, no sensor board |
| Sensors | Optional unit for **Quaddle Scout**: its sensor module (light, distance, gesture, sound), its radar head (a fifth servo that turns the head), and the **Petoi AI vision module**, which swaps in for the sensor module |
| Length | **Modular units**, with suggested 6-, 8- and 12-week paths |
| Grades | **One path**; each lesson ends with a "Go further" challenge for grades 6–8 |
| Coding tool | **Petoi Web Coding Blocks** only (code.petoi.com, runs on Chromebooks) |
| Voice AI | **Platform-neutral**: teach the ideas, with setup steps for **Tuya** and **Xiaozhi**. Turning off the AI core disables all recording |
| Pose2Paw | Schools host it themselves or run it on localhost |
| Simulation | Petoi's **Quaddle Simulator** ([petoi.com/pages/quaddle-robot-dog-simulator](https://www.petoi.com/pages/quaddle-robot-dog-simulator)): control mode for everyone, coding mode for grades 6–8. Plus parts of Datawhale's *Dive into Embodied AI* (supported by the AMD University Program), translated by Petoi |
| Where it lives | This site, at `/quaddle`, built the same way as the Bittle X pages |
| Standards | Same as the Bittle X course: California CS standards, grades 3–5 and 6–8 (assumed; confirm) |

## Lesson format (same as Bittle X)

Every project page keeps the Bittle X structure, so teachers who know that course can pick this one up:

What You'll Learn → Video → Thinking About the Task → Initial Setup → Let's Code! (Tasks 1–2) → Project Takeaways → You-Try → **Go further (grades 6–8)** → Standards Alignment

## Units

### Unit 0: Teacher's Guide (for educators)

- What Quaddle is: a robot dog kit students build themselves, programmed with blocks.
- The three models and what each can do in this course: Builder, Buddy, Scout.
- Classroom setup: computers (Chromebook notes), charging, storage, groups of 2–3 students.
- Student privacy: turning off the AI core with its hardware switch disables all recording; Pose2Paw processes video on the computer and never sends it anywhere.
- Pose2Paw setup: host it on a school server or run it on a Mac, Windows or Linux computer (localhost). It needs Chrome and a webcam.
- Suggested paths (below), standards map, assessment rubric for final projects.

### Unit 1: Meet Quaddle (adapted from Bittle X Topics 1–2)

- Build Quaddle: the body snaps together and 4 screws hold the legs; no soldering.
- Parts: the motion chip (moves the legs), the AI chip (voice), one face screen, four servos (one joint per leg).
- Set up: update the firmware, connect to Web Coding Blocks by USB or Bluetooth, troubleshoot.
- How robots behave: sense → think → act.
- Go further: compare Quaddle (one joint per leg) with Bittle X (two joints per leg). What can each do?

### Unit 2: First Tricks with Blocks (adapted from Bittle X Topic 3)

- Project 2.1 **Moody Quaddle**: show a mood with the face screen, a sound and a move.
- Project 2.2 **Dance Choreography**: sequence built-in skills into a dance.
- Project 2.3 **Random Skills**: let Quaddle surprise you (random numbers).
- Go further: make the dance repeat with a loop and change speed each time.

### Unit 3: How Legs Make a Walk (adapted from Bittle X Topic 4)

- What joints and angles are; the joint blocks.
- Gaits: walk, trot and bound, and how leg timing makes each one.
- Project 3.1 **Joint Loops**: move each leg with loops.
- Project 3.2 **Obstacle Course**: walk and turn around objects.
- Project 3.3 (Scout) **Radar Head Scan**: turn the radar head with loops, like a lookout (adapted from Bittle X Project 4.1).
- Go further: time each gait over 1 meter and graph the results.

### Unit 4: Learn & Replay, Puppeteering (new; replaces Bittle X Topic 4.5 Skill Composer)

- Hold Quaddle, move its legs by hand, and it records the move; tap to replay.
- Why it works: the servos report their position, so the robot can "feel" where its legs are.
- Project 4.1 **Teach a Trick**: record a wave, a bow and a stretch.
- Project 4.2 **Puppet Show**: groups record moves, then perform a short story.
- Go further: record a move, then rebuild the same move with joint blocks. Which is faster to make? Which is more exact?

### Unit 5: Pose2Paw, Your Body Is the Controller (new)

Uses Petoi's [Pose2Paw](https://github.com/PetoiCamp/Pose2Paw) app: a webcam tracks you, and your elbows and knees (or two fingers on each hand) drive Quaddle's four legs.

- What computer vision is: the camera finds your joints and draws a skeleton.
- Project 5.1 **Magic Fingers**: index fingers move the front legs, middle fingers the back legs.
- Project 5.2 **Find the Gait**: discover walk, trot and bound by moving in the right rhythm.
- Project 5.3 **Follow Me**: Body Follow mode; Quaddle's eyes follow you and it steps toward you.
- Go further: race two robots with two players. What rhythm wins? Why?

### Unit 6 (optional, Scout): Sensors and AI Vision (adapted from Bittle X Topics 5–9)

Scout's sensor module sits on its radar head, so the head can turn toward what it senses.

- Project 6.1 **Follow the Light**: the head turns toward a flashlight (Bittle X Topic 7).
- Project 6.2 **Personal Space**: back away when something gets too close (Bittle X Topic 8).
- Project 6.3 **Bark Patrol**: react to hand gestures (Bittle X Topic 9).
- Project 6.4 **Clap Command**: react to a clap or a sound.
- Petoi AI vision module: swap it in for the sensor module, and the camera follows what it sees.
  - Project 6.5 **I See You**: the head tracks a person moving left and right.
- Go further: a simple "sort by color" project inspired by a real classroom, where students trained a vision model and Bittle picked and sorted objects ([r/Petoi post](https://www.reddit.com/r/Petoi/comments/1vrxz29/from_our_first_bittle_v2_classroom_session_to_a/)).

### Unit 7: Talk to Quaddle, Voice AI (new)

Setup steps for Tuya and Xiaozhi; the lessons themselves work with either.

- How a voice assistant works: wake word → speech to text → the AI's reply → the robot's action.
- Give Quaddle a personality on its web settings page.
- Project 7.1 **Ask and Move**: ask Quaddle to do a trick, and watch it pick the right skill.
- Project 7.2 **Robot Rules**: what should a robot do when it doesn't understand? Write the class rules.
- AI literacy: AI can be wrong; what the robot hears, and where it goes; turn off the AI core and nothing is recorded.
- Go further: plan a voice command for a move you recorded in Unit 4.

### Unit 8: Practice in a Simulator (new)

- Why robots practice in simulation first: it's free, fast and nothing breaks.
- **Petoi's [Quaddle Simulator](https://www.petoi.com/pages/quaddle-robot-dog-simulator)**, in class or at home, no robot needed. It opens in control mode (the code pane is hidden): STAND, RECOVER, W A S D to walk and turn, and typed commands such as `ksit` or `kwkF`. Its "Your First Hour" lessons can be reused here.
- **Datawhale's [Dive into Embodied AI](https://github.com/datawhalechina/dive-into-embodied-ai)** (supported by the AMD University Program): Petoi translates selected parts, starting with its browser lab, where students push Quaddle and watch a trained walking program recover.
- Project 8.1 **Stand, Fall, Recover**: make the virtual Quaddle stand, walk, fall and recover.
- Project 8.2 **Push Test**: push the simulated robot in Datawhale's lab. When does it fall? Why?
- Project 8.3 **Sim vs Real**: send the same commands to the simulator and the real Quaddle. What's different?
- Go further: switch the simulator to coding mode, edit the loop in `main.ino` and compile a short routine.

### Unit 9: Final Projects (adapted from Bittle X Topic 10)

- Beginner, medium and advanced project ideas that combine units (for example a recorded move triggered by a voice command, or a Pose2Paw race).
- Demo day: each group presents what they built and what went wrong.

## Suggested paths

| Path | Units |
|---|---|
| 6 weeks | 1, 2, 3, 4, 5, 9 |
| 8 weeks | 1, 2, 3, 4, 5, 7, 8, 9 |
| 12 weeks | All, including 6 (needs Scout); longer units take 2 weeks |

## What changes from the Bittle X course

- **Kept and adapted:** setup, intro to robot dogs, first tricks, joints and loops, obstacle course, final projects.
- **Replaced:** Skill Composer becomes Learn & Replay (record moves by hand).
- **Moved to an optional Scout unit:** the light, distance and gesture lessons, plus a new sound project. Buddy has no sensor module. The PIR and touch lessons are dropped.
- **New:** Pose2Paw, voice AI, simulation.
- **Head lessons:** Scout only, using its radar head (Buddy has one joint per leg and no head).

## Open questions for Kai

1. **Petoi AI vision module:** this repo shows it swapping in for Scout's sensor module and following a person left and right (`QuaddleKS/kickstarter/video/sensor-accessory-ad-scripts.md`; Seeed makes it). It doesn't say whether it also fits Buddy, or what it recognizes besides people. Project 6.5 assumes person tracking only.
2. **Translating Datawhale's tutorial:** it's licensed CC BY-NC-SA 4.0. Translated parts must credit Datawhale, stay non-commercial, and be shared under the same license. A free curriculum page probably fits, but because Petoi sells the robot, asking Datawhale first would be safer. They already feature Quaddle, so it's a natural ask.
3. **Standards:** reuse the California CS standards (grades 3–5 and 6–8) from the Bittle X course?

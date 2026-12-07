# Quaddle Curriculum: Outline (draft)

**Status:** Draft outline for review (Kai, 2026-12-06). No lessons written yet.
**Audience:** beginners; students in grades 3–8 and their educators.
**Based on:** the Bittle X Web Block Coding Curriculum in this repo, plus Quaddle's new features.

## Decisions so far (Kai, 2026-12-06)

| Question | Decision |
|---|---|
| Baseline robot | **Quaddle Buddy**: Learn & Replay and voice AI, no sensor board |
| Sensors | Optional unit for **Quaddle Scout** (built-in sensor board) and the **Petoi AI vision module** |
| Length | **Modular units**, with suggested 6-, 8- and 12-week paths |
| Grades | **One path**; each lesson ends with a "Go further" challenge for grades 6–8 |
| Coding tool | **Petoi Web Coding Blocks** only (code.petoi.com, runs on Chromebooks) |
| Voice AI | **Platform-neutral**: teach the ideas, with setup steps for each supported service |
| Sim2real | Datawhale's *Dive into Embodied AI* (supported by the AMD University Program), plus Petoi's simulator **quaddle-sim.petoi.com** for play at home |
| Standards | Same as the Bittle X course: California CS standards, grades 3–5 and 6–8 (assumed; confirm) |

## Lesson format (same as Bittle X)

Every project page keeps the Bittle X structure, so teachers who know that course can pick this one up:

What You'll Learn → Video → Thinking About the Task → Initial Setup → Let's Code! (Tasks 1–2) → Project Takeaways → You-Try → **Go further (grades 6–8)** → Standards Alignment

## Units

### Unit 0: Teacher's Guide (for educators)

- What Quaddle is: a robot dog kit students build themselves, programmed with blocks.
- The three models and what each can do in this course: Builder, Buddy, Scout.
- Classroom setup: computers (Chromebook notes), charging, storage, groups of 2–3 students.
- Student privacy: the hardware switch that cuts power to the AI module; Pose2Paw processes video on the computer and never sends it anywhere.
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

### Unit 6 (optional): Sensors and AI Vision, for Scout or the Petoi AI Vision Module (adapted from Bittle X Topics 5–9)

- Scout's sensor board: motion (PIR), touch, microphones.
  - Project 6.1 **Sleepy Guard**: sleep until motion, then wake and bark.
  - Project 6.2 **Don't Take My Bone**: react when touched.
- Petoi AI vision module: the camera recognizes things and Quaddle reacts.
  - Project 6.3 **I See You**: do a trick when the camera sees a face or an object.
- Go further: a simple "sort by color" project inspired by a real classroom, where students trained a vision model and Bittle picked and sorted objects ([r/Petoi post](https://www.reddit.com/r/Petoi/comments/1vrxz29/from_our_first_bittle_v2_classroom_session_to_a/)).

### Unit 7: Talk to Quaddle, Voice AI (new)

- How a voice assistant works: wake word → speech to text → the AI's reply → the robot's action.
- Give Quaddle a personality on its web settings page.
- Project 7.1 **Ask and Move**: ask Quaddle to do a trick, and watch it pick the right skill.
- Project 7.2 **Robot Rules**: what should a robot do when it doesn't understand? Write the class rules.
- AI literacy: AI can be wrong; what the robot hears, and where it goes; the AI on/off switch.
- Go further: plan a voice command for a move you recorded in Unit 4.

### Unit 8: Practice in a Simulator (new)

- Why robots practice in simulation first: it's free, fast and nothing breaks.
- **At home:** [quaddle-sim.petoi.com](https://quaddle-sim.petoi.com/), Petoi's online Quaddle simulator.
- **In class:** the online lab from Datawhale's [Dive into Embodied AI](https://github.com/datawhalechina/dive-into-embodied-ai) (supported by the AMD University Program). It runs in the browser with no install; students drive Quaddle and other robots and push them to see how a trained walking program recovers.
- Project 8.1 **Push Test**: push the simulated robot. When does it fall? Why?
- Project 8.2 **Sim vs Real**: run the same walk on the real Quaddle and the simulator. What's different?
- Go further: look at the tutorial's notes on Quaddle failing on slopes and steps; what would you change?

### Unit 9: Final Projects (adapted from Bittle X Topic 10)

- Beginner, medium and advanced project ideas that combine units (for example a recorded move triggered by a voice command, or a Pose2Paw race).
- Demo day: each group presents what they built and what went wrong.

## Suggested paths

| Path | Units |
|---|---|
| 6 weeks | 1, 2, 3, 4, 5, 9 |
| 8 weeks | 1, 2, 3, 4, 5, 7, 8, 9 |
| 12 weeks | All, including 6 (needs Scout or the AI vision module); longer units take 2 weeks |

## What changes from the Bittle X course

- **Kept and adapted:** setup, intro to robot dogs, first tricks, joints and loops, obstacle course, final projects.
- **Replaced:** Skill Composer becomes Learn & Replay (record moves by hand).
- **Moved to an optional unit:** the sensor lessons (PIR, touch, light, IR, gesture). Buddy has no sensor board.
- **New:** Pose2Paw, voice AI, simulation.
- **Dropped unless confirmed:** head and neck joint lessons (Quaddle has one joint per leg).

## Open questions for Kai

1. **Web Coding Blocks:** does it support Quaddle today, including the face screen and replaying moves recorded with Learn & Replay? Units 2–4 depend on it.
2. **Pose2Paw on Chromebooks:** the app starts from a launcher (Mac, Windows or Linux) that runs a small local server, which school Chromebooks can't do. Could it be hosted online, like quaddle-sim.petoi.com? Otherwise Unit 5 needs a Mac or Windows laptop with a webcam.
3. **quaddle-sim.petoi.com:** the page opens on the firmware's Arduino code with a Compile button. Is there a simpler mode for kids (buttons or blocks)? If not, it fits the grades 6–8 "Go further" better than elementary play at home.
4. **Petoi AI vision module:** does it plug into Buddy, or only Scout? What can it recognize out of the box?
5. **Scout's fifth servo:** what does it move? If it's a head, Unit 3 can keep a head-joint project for Scout.
6. **Datawhale tutorial:** it's in Chinese and licensed CC BY-NC-SA 4.0. We can link to it, but not copy its content into a curriculum we sell. Is there an English version for US classrooms?
7. **Voice AI:** which services ship with Buddy today, and do any have a classroom or student-privacy setting?
8. **Where it lives:** a new section of this site (for example `/quaddle`), built the same way as the Bittle X pages?

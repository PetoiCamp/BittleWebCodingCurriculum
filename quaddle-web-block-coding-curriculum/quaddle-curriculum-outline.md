# Quaddle Curriculum: Outline (draft)

**Status:** Draft outline for review (Kai, 2026-12-06). No lessons written yet.
**Audience:** beginners; students in grades 3–8 and their educators.
**Based on:** the Bittle X Web Block Coding Curriculum in this repo, plus Quaddle's new features.

## Decisions so far (Kai, 2026-12-06)

| Question | Decision |
|---|---|
| Baseline robot | **Quaddle Buddy**: Learn & Replay, voice AI, a PIR motion sensor, a gyroscope and touch buttons on the back of the cover |
| Sensors | Core, on every model: the PIR sensor, the gyroscope and the touch buttons on the back of the cover. Add-on: the **Petoi AI vision module** ($39), which works on every model. Optional: the radar head, on **Quaddle Scout** or on Builder Plus with a radar head (Builder Plus + radar head = Scout without AI). It carries the sensor module (light, distance, gesture, loudness) and is turned by a fifth servo |
| Length | **Modular units**, with suggested 6-, 8- and 12-week paths |
| Grades | **One path**; each lesson ends with a "Go further" challenge for grades 6–8 |
| Coding tool | **Petoi Web Coding Blocks** only (code.petoi.com, runs on Chromebooks) |
| Voice AI | **Platform-neutral**: teach the ideas, with setup steps for **Tuya** and **Xiaozhi**. Turning off the AI core disables all recording |
| Pose2Paw | Schools host it themselves or run it on localhost |
| Simulation | Petoi's **Quaddle Simulator** ([petoi.com/pages/quaddle-robot-dog-simulator](https://www.petoi.com/pages/quaddle-robot-dog-simulator)): introduced in Unit 1 so students can practice at home, with short at-home tasks in Units 1–5; control mode for everyone, coding mode for grades 6–8. Plus parts of Datawhale's *Dive into Embodied AI* (supported by the AMD University Program), translated by Petoi |
| Where it lives | learning.petoi.com/quaddle, built the same way as the Bittle X pages |
| Big idea | **Physical AI = sense, think, act.** Every unit is tagged with the part it teaches |
| Standards | Same as the Bittle X course: California CS standards, grades 3–5 and 6–8 |

## Lesson format (same as Bittle X)

Every project page keeps the Bittle X structure, so teachers who know that course can pick this one up. Each unit also carries a tag, **Sense**, **Think** or **Act**, so students see where it fits in physical AI:

What You'll Learn → Video → Thinking About the Task → Initial Setup → Let's Code! (Tasks 1–2) → Project Takeaways → You-Try → **At home (simulator, optional)** → **Go further (grades 6–8)** → Standards Alignment

## Units

### Unit 0: Teacher's Guide (for educators)

- What Quaddle is: a robot dog kit students build themselves, programmed with blocks.
- The three models and what each can do in this course: Builder Plus (Learn & Replay, PIR sensor and gyroscope, no AI module), Buddy and Scout. A Builder Plus classroom can run Units 1–5, 8 and 9 and Unit 7's built-in sensor lessons (PIR, touch, gyroscope); with a radar head added (Builder Plus + radar head = Scout without AI), it can also run the radar head and sensor module projects. Voice AI needs Buddy or Scout. The AI vision module works on every model, Builder Plus included.
- Classroom setup: computers (Chromebook notes), charging, storage, groups of 2–3 students.
- Student privacy: turning off the AI core with its hardware switch disables all recording; Pose2Paw processes video on the computer and never sends it anywhere.
- Pose2Paw setup: host it on a school server or run it on a Mac, Windows or Linux computer (localhost). It needs Chrome and a webcam.
- Suggested paths (below), standards map, assessment rubric for final projects.
- Teaching approach, from Nauči Kod, a coding school that uses Bittle: "first build it, see it work, understand the pipeline, then go deeper." Their teacher's advice: it's "not a 'toy' robot, it has a real learning curve," so give it a clear lesson structure.
- Free resources for teachers: Petoi's Physical AI page (petoi.com/pages/quadruped-physical-ai) and the Tiny Robot Learning papers on making robot learning accessible.

### Unit 1: Meet Quaddle (adapted from Bittle X Topics 1–2) · Sense, Think, Act

- Build Quaddle: the body snaps together and 4 screws hold the legs; no soldering.
- What physical AI is: a robot that **senses**, **thinks** and **acts**. Quaddle's parts each do one of these jobs.

**Quaddle's parts, sorted by job:**

| Job | Part | What it does | Models |
|---|---|---|---|
| Sense | Gyroscope | Feels tilting and falling, so Quaddle can keep its balance and get back up | All |
| Sense | PIR motion sensor | Notices when someone moves nearby | All |
| Sense | Touch buttons on the back of the cover | Feel a pat or a poke | All |
| Sense | Microphone | Hears your voice | Buddy, Scout |
| Sense | Sensor module on the radar head | Light, distance, hand gestures and loudness | Scout, or Builder Plus with a radar head |
| Sense | AI vision module (add-on) | A camera that recognizes people, faces and objects | All |
| Think | Motion chip (ESP32-S3) | Runs Quaddle's main program (OpenCat): reads the sensors, runs your code, and tells the servos where to go | All |
| Think | AI chip (ESP32-S3) | Listens and talks, connects to an AI service over Wi-Fi, and sends commands to the motion chip | Buddy, Scout |
| Act | Four leg servos | Small motors, one per leg, each turning the shoulder and knee together. They also report their position, which is how Learn & Replay works | All |
| Act | Fifth servo | Turns the radar head | Scout, or Builder Plus with a radar head |
| Act | Face screen | Shows Quaddle's face and moods | To confirm per model |
| Act | Buzzer | Plays beeps and melodies | All |
| Act | Toe wheels | Let Quaddle glide | All |
| Power | Battery | Swappable, charges by USB-C | All |

**How the parts work together** (follow one message through the robot):
- **Pat its back:** touch button (sense) → motion chip decides "happy!" (think) → face screen smiles, buzzer plays a tune, legs wiggle (act).
- **Say "shake hands":** microphone (sense) → AI chip and the AI service understand you (think) → the AI chip sends a command over a wire to the motion chip → servos move the leg (act).
- **Why two chips?** The motion chip keeps the legs moving smoothly while the AI chip listens and talks. One switch picks the AI chip or a Raspberry Pi Zero as the "big brain"; turn the AI chip off and nothing is recorded.

**Activities:**
- Project 1.1 **Parts Map**: find each part on your robot and label a diagram with sense, think or act.
- Project 1.2 **Be the Robot**: role-play a message. Students act as the touch button, the motion chip and the servos, passing message cards from sense to think to act. Add the microphone and AI chip for Buddy and Scout.
- Set up: update the firmware, connect to Web Coding Blocks by USB or Bluetooth, troubleshoot.
- First win (5 minutes): teach Quaddle a wave by moving its leg by hand, then replay it. Unit 5 goes deeper.
- At home: open the [Quaddle Simulator](https://www.petoi.com/pages/quaddle-robot-dog-simulator) in a browser, no robot needed. Make it STAND, walk with W A S D, fall, then RECOVER.
- Go further: compare Quaddle (one joint per leg) with Bittle X (two joints per leg). What can each do? Why does a robot that listens and walks at the same time use two chips?

### Unit 2: First Tricks with Blocks (adapted from Bittle X Topic 3) · Act

- Project 2.1 **Moody Quaddle**: show a mood with the face screen, a sound and a move.
- Project 2.2 **Compose a Melody**: write "Twinkle, Twinkle" with the music blocks. Notes are numbers (14 = middle C, +1 = a half step, +2 = a whole step) and durations are fractions of a second (4 = ¼ second). Based on Petoi's [Melody Creation guide](https://guide.petoi.com/applications/melody-creation).
- Project 2.3 **Sing and Dance**: Quaddle plays a song while it dances (it can play music and move at the same time). The moves don't follow the beat on their own, so students add up the note durations to get the song's length and plan moves to fit.
- Project 2.4 **Random Skills**: let Quaddle surprise you (random numbers).
- At home: type built-in skill commands into the simulator, such as `ksit` (sit) and `kbalance` (stand), and plan tomorrow's dance.
- Go further: make the dance repeat with a loop and change speed each time.
- Go further: move a whole song up or down by adding the same number to every note. Why does +12 sound like the same note, only higher?

### Unit 3: Joints and Moves (adapted from Bittle X Topic 4) · Act

- What joints and angles are; the joint blocks. Quaddle has one joint per leg, which drives both the shoulder and the knee.
- Project 3.0 **Moves Quaddle Can Do**: walk, strafe sideways, spin in place and glide on its toe wheels. Which one is fastest? Which needs the most room?
- Project 3.1 **Joint Loops**: move each leg with loops.
- Project 3.2 **Obstacle Course**: walk and turn around objects.
- At home: drive the virtual Quaddle through a route with W A S D, then try the simulator page's example joint command, `m0 -30 0 30`, and see what moves.
- Project 3.3 (radar head: Scout, or Builder Plus with a radar head) **Radar Head Scan**: turn the radar head with loops, like a lookout (adapted from Bittle X Project 4.1).
- Go further: time each built-in move over 1 meter and graph the results.

### Unit 4: How Four Legs Work Together, with Pose2Paw (new) · Sense, Act

**Goal:** students understand the gait mechanism of a quadruped: how it coordinates four legs to move without falling over. They feel it with their own bodies through Pose2Paw, then explain it.

Uses Petoi's [Pose2Paw](https://github.com/PetoiCamp/Pose2Paw) app: a webcam tracks you, and your elbows and knees (or two fingers on each hand) drive Quaddle's four legs, one joint each.

**Key ideas:**
- **Stance and swing:** at any moment, each leg is either pushing on the ground (stance) or moving forward in the air (swing).
- **Support:** a robot stays up when its body's weight is over the area between the feet on the ground. Three feet down make a stable triangle; two feet down is a balancing act.
- **Timing:** a gait is a timing pattern, meaning which legs swing together and in what order.
- **Speed vs stability:** more legs in the air means faster, but harder to balance.

**The three gaits:**
- **Walk:** one leg swings at a time while three stay down (a tripod). Slow, but always stable.
- **Trot:** diagonal legs swing together (front left with back right, then front right with back left). Faster; two feet down at a time.
- **Bound:** the front pair, then the back pair. Fastest, and hardest to balance.

**Activities:**
- Warm-up, no robot: groups of four students, each one is a leg. Act out a walk, a trot and a bound to a clapped beat. Who's on the ground at each beat?
- Project 4.1 **Magic Fingers**: learn the controls. Index fingers move the front legs, middle fingers the back legs. (How Pose2Paw senses you: the camera finds your joints and draws a skeleton, on the computer, with no video sent anywhere.)
- Project 4.2 **Find the Gait**: make Quaddle walk, trot and bound by moving in the right rhythm. Fill in a gait chart: which legs were on the ground at each beat?
- Project 4.3 **Why Did It Fall?**: break the pattern on purpose, such as lifting both left legs together. What happens? Use the support triangle to explain it.
- Go further: rebuild one gait in Web Coding Blocks with the joint blocks and loops from Unit 3, using your gait chart as the plan. Pose2Paw and Web Coding Blocks are separate apps, so disconnect Pose2Paw from the robot first. Then measure how far each gait goes in 10 seconds and explain the speed vs stability trade-off.
- At home: walk the virtual Quaddle forward slowly and watch its legs. Which legs move together? Fill in a gait chart.
- Extra: race two robots with two players, or try Body Follow, where Quaddle's eyes follow you and it steps toward you.

### Unit 5: Learn & Replay, Puppeteering (new; replaces Bittle X Topic 4.5 Skill Composer) · Act

- Hold Quaddle, move its legs by hand, and it records the move; tap to replay.
- Why it works: the servos report their position, so the robot can "feel" where its legs are.
- Save it: recorded moves can be saved as skills and then called from Web Coding Blocks and Quaddle's other languages (Python, MicroPython, C++). *Coming: Petoi is adding this; write the lesson steps once it ships.*
- Project 5.1 **Teach a Trick**: record a wave, a bow and a stretch.
- Project 5.2 **Puppet Show**: groups record moves, then perform a short story.
- Project 5.3 **Hand-Made Walk**: record a walking step by hand, then replay it. Does it move forward or fall? Use the gait chart and support triangle from Unit 4 to explain why.
- Project 5.4 **My Moves in Code**: save your recorded moves, then call them from Web Coding Blocks in a routine, such as a dance made only of your own moves set to a melody from Unit 2.
- At home: in the simulator, try the same trick by typing commands, and compare it with the move you made by hand.
- Go further: call the same saved move from Python. Same move, different language.
- Go further: record a move, then rebuild the same move with joint blocks. Which is faster to make? Which is more exact?
- Go further: open a recorded move in Skill Composer (Petoi Desktop App) and edit it step by step. Nauči Kod's students started with Skill Composer to see "how motion works step by step".

### Unit 6: Talk to Quaddle, Voice AI (new) · Sense, Think, Act

Setup steps for Tuya and Xiaozhi; the lessons themselves work with either.

- How a voice assistant works: wake word → speech to text → the AI's reply → the robot's action.
- Give Quaddle a personality on its web settings page.
- Project 6.1 **Ask and Move**: ask Quaddle to do a trick, and watch it pick the right skill.
- Project 6.2 **Robot Rules**: what should a robot do when it doesn't understand? Write the class rules.
- AI literacy: AI can be wrong; what the robot hears, and where it goes; turn off the AI core and nothing is recorded.
- Project 6.3 **AI Composer**: the teacher asks an AI chatbot for a melody in Petoi's number format, and the class plays it on Quaddle. Does it sound right? Fix the wrong notes by ear: AI output needs checking.
- Go further: plan a voice command for a move you recorded in Unit 5.
- Go further: run AI on your own device with Petoi's [opencat-gemma](https://github.com/PetoiCamp/opencat-gemma), which runs Google Gemma on a phone or laptop and controls Quaddle with nothing sent to the cloud. Compare it with cloud AI: which is faster? Which keeps your voice private?

### Unit 7: Sensors and AI Vision (adapted from Bittle X Topics 5–9) · Sense, Think

**Built-in sensors on every model (core):**
- Project 7.1 **Sleepy Guard**: sleep until the PIR sensor sees motion, then wake and bark, or play an alarm tune (Bittle X Topic 5).
- Project 7.2 **Pet Me**: react to the touch buttons on the back of the cover, happy for a pat (with a happy tune), grumpy for a poke (adapted from Bittle X Topic 6).
- Project 7.3 **Tip Me Over**: the built-in gyroscope senses when Quaddle tilts or falls; watch it recover. Try the same thing with RECOVER in the simulator.

**Petoi AI vision module (add-on, every model):** an AI camera that recognizes people, human and animal faces, postures, gestures and 80 kinds of objects. Students can also train their own model in the browser with SenseCraft AI.
- Project 7.4 **I See You**: Quaddle reacts when it sees a person or a face.
- Project 7.5 **Object Spotter**: a different trick for each object it recognizes, such as a cup, a ball or a book.
- Go further: train a model that tells two colors or toys apart, then make Quaddle react differently to each. It's a simpler version of a project by Nauči Kod's students (ages 14–18), who trained a vision model, soldered a camera board to Bittle and had it sort blue and yellow objects ([r/Petoi post](https://www.reddit.com/r/Petoi/comments/1vrxz29/from_our_first_bittle_v2_classroom_session_to_a/)).

**Radar head and sensor module (optional: Scout, or Builder Plus with a radar head):** the sensor module sits on the radar head, so the head can turn toward what it senses.
- Project 7.6 **Follow the Light**: the head turns toward a flashlight (Bittle X Topic 7).
- Project 7.7 **Personal Space**: back away when something gets too close (Bittle X Topic 8).
- Project 7.8 **Bark Patrol**: react to hand gestures (Bittle X Topic 9).
- Project 7.9 **Too Loud!**: react when the room gets loud, like a clap or a shout, and answer with a melody (the sound sensor measures loudness only, not words).

### Unit 8: Simulators, Going Deeper (new) · Think, Act

Students have used the Quaddle Simulator at home since Unit 1. This unit asks why engineers simulate, and compares simulation with the real robot.

- Why robots practice in simulation first: it's free, fast and nothing breaks.
- **Petoi's [Quaddle Simulator](https://www.petoi.com/pages/quaddle-robot-dog-simulator)**, no robot needed. It opens in control mode (the code pane is hidden): STAND, RECOVER, W A S D to walk and turn, and typed commands such as `ksit` or `kwkF`. Its "Your First Hour" lessons can be reused here.
- **Datawhale's [Dive into Embodied AI](https://github.com/datawhalechina/dive-into-embodied-ai)** (supported by the AMD University Program): Petoi translates selected parts, starting with its browser lab, where students push Quaddle and watch a trained walking program recover.
- Project 8.1 **Stand, Fall, Recover**: make the virtual Quaddle stand, walk, fall and recover.
- Project 8.2 **Push Test**: push the simulated robot in Datawhale's lab. When does it fall? Why?
- Project 8.3 **Sim vs Real**: send the same commands to the simulator and the real Quaddle. What's different?
- Discussion: why do engineers still test on a real robot? (A simulator can't copy every real sensor reading, motor and bump.)
- Go further: switch the simulator to coding mode, edit the loop in `main.ino` and compile a short routine.
- Go further (to check first): [Embodiment Arena](https://www.emergencebydesign.com/tools/embodiment_arena/embodiment-arena-v0.9.6/embodiment_arena.html#/catalog), an outside browser tool with a MuJoCo model of Quaddle (MuJoCo is a physics simulator researchers use). It's in English, but not yet tested for kids.

### Unit 9: Final Projects (adapted from Bittle X Topic 10)

- Beginner, medium and advanced project ideas that combine units (for example a recorded move triggered by a voice command, or a Pose2Paw race).
- Project idea **Robot Band**: several Quaddles each play one part of a song, with a dance.
- What real teams built with Quaddle and Bittle, for inspiration: Pose2Paw (Petoi); Family Petoi, where Quaddle walks to a water bottle when asked, and Bolt (both from a Google Gemma hackathon); Nauči Kod's sorting robot.
- Demo day: each group presents what they built and what went wrong.

## After the course: where to go next

- Petoi's free 4-session block-coding course, the free Python curriculum by Segun Akinyemi, and the free C++ curriculum (all linked from petoi.com/pages/quadruped-physical-ai).
- Quaddle also runs MicroPython, Python and C++ (Arduino IDE), so students keep the same robot as they grow.

## Suggested paths

| Path | Units |
|---|---|
| 6 weeks | 1, 2, 3, 5, 7 (built-in sensors), 9 (Unit 4 needs webcam laptops, so the short path skips it) |
| 8 weeks | 1, 2, 3, 4, 5, 6, 7 (built-in sensors), 9; the simulator as homework throughout |
| 12 weeks | All units, including the AI vision module and radar head projects; longer units take 2 weeks |

## What changes from the Bittle X course

- **Kept and adapted:** setup, intro to robot dogs, first tricks, joints and loops, obstacle course, final projects.
- **Replaced:** Skill Composer becomes Learn & Replay (record moves by hand).
- **Sensors:** PIR and touch stay core lessons, on every model. Light, distance and gesture move to optional radar head projects (Scout, or Builder Plus with a radar head), plus a new loudness project. The AI vision module adds new projects.
- **New:** Pose2Paw, voice AI, simulation.
- **Head lessons:** need the radar head, on Scout or Builder Plus (Buddy has one joint per leg and no head).

## Next steps

1. **Datawhale permission (Petoi):** their tutorial is CC BY-NC-SA 4.0. Petoi will ask Datawhale before translating parts. Translations credit Datawhale and keep the same license.
2. **AI vision module product page:** its compatibility list names Bittle X, Bittle X+Arm and Nybble Q, not Quaddle. Add Quaddle (Builder Plus, Buddy and Scout) before the curriculum links to it.
3. **Write the lessons:** start with Units 1–3 and 5 (they reuse the most Bittle X material), then Pose2Paw (Unit 4) and sensors.

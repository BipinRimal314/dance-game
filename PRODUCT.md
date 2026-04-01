# Dance Game — Camera-Based Progressive Dance Trainer

**Status: Research / In Progress**
**Feasibility: Technically viable. Content creation is the hard problem.**

**One line:** A camera-based dance game that actually teaches you to dance, not just scores you on mimicry.

**The gap:** Just Dance scores you on right-hand accelerometer movements. STEEZY teaches dance via video with no scoring. Nobody has shipped a camera-based dance game that uses real pose estimation to both teach and evaluate your full-body movement progressively.

**Scale of effort:** This is NOT a 2-week app. This is a 6-12 month project requiring Unity/Unreal, 3D character animation, choreography creation pipeline, music pipeline, and pose comparison algorithms. It's the most ambitious thing in the project queue.

---

## Market Analysis

### The Big Players

| Product | Revenue/Scale | Model | What It Does | What It Doesn't |
|---------|--------------|-------|-------------|----------------|
| **Just Dance** (Ubisoft) | 80M+ copies sold | $40-60 game + Just Dance+ subscription (300+ songs) | Phone accelerometer scores right-hand movement against choreography | No full-body tracking. No teaching. No progression. |
| **Beat Saber** (Meta) | $250M+ lifetime | $30 game + DLC packs ($2-12 each) | VR rhythm game, slash blocks to beat | Not dance. Requires VR headset. |
| **STEEZY Studio** | 1M+ downloads, 4.7 stars | Subscription | 1,500+ video dance classes, 150+ instructors, 12+ styles | Webcam mirror only. No scoring. No evaluation. |
| **Apple Fitness+** | Part of $100B+ Apple Services | $9.99/month | Dance as 1 of 12 workout types, Apple Watch HR tracking | No pose estimation. No scoring. No dance teaching. |
| **Dance Central** | Dead (Xbox Kinect) | Was $40-60 | Full-body Kinect tracking, actual dance scoring | Platform died. Proved the concept works. |

### Market Size

| Segment | Size | Growth |
|---------|------|--------|
| Global gaming | $522.5B (2024) | ~6% CAGR |
| Mobile gaming | $126B (2024) | ~8% CAGR |
| Digital fitness apps | $7B+ | ~15% CAGR |
| Exergaming | $12-15B | ~10-12% CAGR |

### Demographics
- Primary: Women 16-30 who dance for fun/fitness (casual gamers)
- Secondary: Dance students wanting practice feedback at home
- Tertiary: Families / party game audience
- Underserved niche: people who want to LEARN choreography with real scoring feedback

### The Gap Nobody Has Filled
Just Dance teaches party moves without real body tracking. STEEZY teaches real dance without scoring. Dance Central proved camera-based full-body dance scoring works, but it died with the Kinect. Nobody has rebuilt Dance Central's approach with modern pose estimation on phones/tablets.

73 MediaPipe dance projects exist on GitHub. Zero have reached production quality. This is either a massive opportunity or a graveyard.

---

## Technical Feasibility

### Pose Estimation: Solved

MediaPipe Pose Landmarker provides 33 body landmarks in both 2D and 3D, running in real-time on-device. This is the same tech powering Stage Simulator. Performance: 30+ FPS on modern phones.

**For dance, the challenge is speed:** presentation coaching needs 15-25fps (a person moves slowly). Dance moves happen fast. Some moves complete in 500ms. At 30fps, that's only 15 frames to capture a full move. Fast moves may need the Heavy model variant for accuracy.

### Pose Comparison: Mostly Solved

Multiple approaches exist for comparing "your pose" to "reference pose":

| Method | What It Does | Dance Suitability |
|--------|-------------|-------------------|
| **Cosine similarity** | Treat pose as vector, compare angle | Fast, good for static poses. Misses timing. |
| **Dynamic Time Warping (DTW)** | Aligns two temporal sequences that may vary in speed | Essential for dance. Handles being slightly ahead/behind the beat. |
| **Procrustes analysis** | Optimally aligns two point sets (handles different body sizes) | Important for fairness. Different body shapes should score equally. |
| **Joint angle comparison** | Convert landmarks to bone angles, compare angles | Scale-invariant. Doesn't care about height/arm length. |
| **Weighted scoring** | Weight joints by importance per move | Arms matter more for arm moves, legs for footwork. |

**Practical approach:** Frame-by-frame cosine similarity for real-time visual feedback (green/yellow/red overlay on your body). DTW on completed sequences for final scoring. Procrustes normalization to handle different body sizes.

**Latency requirement:** <100ms from camera frame to visual feedback. MediaPipe at 30fps gives ~33ms per frame. Comparison algorithms add <5ms. Feasible.

### Game Engine: Unity (Recommended)

| Factor | Unity | Unreal Engine 5 |
|--------|-------|-----------------|
| **Cost** | Free under $200K revenue | Free under $1M revenue, then 5% royalty |
| **MediaPipe integration** | **homuler/MediaPipeUnityPlugin** — 2,300 stars, MIT license, actively maintained, supports Pose/Hand/Face landmarks. Desktop + Android + iOS. | No established MediaPipe plugin. Would need custom integration. |
| **Mobile performance** | Excellent (Beat Saber was built in Unity) | Heavy runtime, larger builds, worse on mobile |
| **3D characters** | Mixamo (free), VRoid Studio, custom Blender | MetaHuman (photorealistic but overkill) |
| **Community** | Larger indie community, more tutorials | More AAA-focused |
| **Verdict** | **Use this.** MediaPipe plugin exists. Mobile-friendly. Indie-proven. | Only if targeting AAA-quality VR. |

### ARKit Body Tracking (Alternative for iOS-only)
- A12 chip or newer + TrueDepth camera
- Real-time body tracking with joints and bones
- LiDAR enhances depth but isn't required
- **Limitation:** iOS-only. Locks out Android/web. MediaPipe is cross-platform.
- **Verdict:** Consider for an iOS-exclusive premium version later. Not for V1.

### Avatar Animation
- **Kalidokit** (5,600 GitHub stars): Converts MediaPipe pose data into blendshapes and kinematics for avatar animation. Could power real-time "your 3D avatar mirrors your body" feature.
- **Mixamo** (Adobe, free): Library of 3D characters and dance animations. Can provide reference choreography characters.
- **Ready Player Me**: Discontinued January 2026. Not viable.

---

## The Three Hard Problems

### Problem 1: Choreography Creation

This is the actual moat. Just Dance spends millions per year on professional choreographers and motion capture studios.

**Options for an indie:**

| Approach | Cost | Quality | Scalability |
|----------|------|---------|-------------|
| **Pro mo-cap studio** | $50-500K+ setup | Highest | Lowest (expensive per song) |
| **Rokoko Smartsuit Pro II** | ~$2-3K (indie bundle) | High | Medium (need a dancer) |
| **Rokoko Vision** (free tier) | $0 (webcam to 3D, 15s clips) | Medium | High (anyone can record) |
| **Plask / Move.ai / DeepMotion** | Freemium (video upload to 3D) | Medium-High | High |
| **AI generation (EDGE)** | $0 (MIT license, pretrained) | Medium (improving rapidly) | Highest |
| **Community-created** | $0 | Variable | Highest |

**Recommended approach for V1:**
1. Record yourself (or a friend) dancing via phone camera
2. Upload to Plask or Rokoko Vision to get 3D skeleton data
3. Clean up in Blender
4. Export as reference choreography for the game
5. This gets you 10-20 choreographies for V1 at near-zero cost

**Long-term:** Community-created content (Beat Saber model). Users record themselves dancing, upload as "challenges," others try to match. Quality curation via voting. This is the scalable solution.

**AI generation (EDGE from Stanford):**
- MIT license, pretrained models available
- Generates 5-second dance clips from any .wav file
- Clips are stitchable to arbitrary length
- "Human raters strongly prefer EDGE" over previous methods
- **Status:** Research-grade, not production-grade. But the field is moving fast (41+ papers in 2 years: MambaDance, Lodge++, MotionRAG-Diff, DanceChat, ChoreoMuse, X-Dancer, MuseDance)
- **By the time this game ships (6-12 months), AI choreography may be production-ready**

### Problem 2: Music

**The reality:** Major label songs cost $10K-$500K each to license. That's Just Dance's moat. An indie cannot compete on licensed music.

**Viable approaches:**

| Approach | Pros | Cons |
|----------|------|------|
| **Royalty-free music** | Cheap/free. Epidemic Sound, Artlist, independent artists. | Not "hits." Users may not know the songs. |
| **Original compositions** | Full control, no licensing issues | Need to commission or create music |
| **User-supplied music** | Infinite library, users bring their own | Legal gray area, no choreography exists for arbitrary songs |
| **BPM-synced procedural** | Game generates beat maps from any audio | No choreography, just rhythm matching (like Beat Saber custom songs) |

**Recommended approach:**
- V1 launches with 10-20 original/royalty-free tracks with handmade choreographies
- Add "freestyle mode" where users import their own music; game does BPM detection (Essentia library, open source, used by Crypt of the NecroDancer) and scores on beat-alignment and movement quality, not specific choreography
- Community choreography uploads for popular songs later (same legal model as Beat Saber custom maps: game doesn't distribute music, users supply their own)

### Problem 3: AI Cannot Fully Evaluate 3D Models Yet

**Current state:**
- MediaPipe gives 2D + 3D landmarks, but the 3D is estimated from monocular camera (depth is inferred, not measured)
- Joint occlusion is a real problem: when your arm passes behind your body, MediaPipe loses tracking
- Fast movements cause motion blur, reducing landmark accuracy
- No standardized dance scoring benchmark exists in the research community

**What this means:**
- Scoring will have error margins, especially for fast or complex moves
- Floor work (breakdancing, contemporary) where limbs overlap is hardest
- Standing choreography (hip-hop, K-pop, salsa basics) is most feasible to score accurately
- V1 should focus on dance styles with clear, standing, separated-limb movements

**Mitigation:**
- Weight scoring toward clearly visible joints (arms, head, torso) and de-weight occluded joints
- Use confidence scores from MediaPipe to exclude low-confidence frames from scoring
- Focus on timing (are you on beat?) + gross body position (are you roughly in the right pose?) rather than precise joint angles
- The score should feel fair even if it's not millimeter-precise

---

## Open-Source Dance Datasets

| Dataset | Size | What It Contains |
|---------|------|-----------------|
| **AIST++** | 5.2 hours, 1,408 sequences | 3D dance motion, 10 street dance genres, multi-view video. Standard benchmark. |
| **AIST Dance DB** | 515GB full | 40 professional dancers, 9 camera angles, 10 genres |
| **ChoreoSpectrum3D** | 70.32 hours, 4 genres | From EnchantDance (Dec 2023) |
| **MotionVerse** | 320,000 sequences | Large Motion Model (April 2024) |

These can provide reference motion data for training scoring algorithms and potentially for generating reference choreographies.

---

## Existing Projects (GitHub)

| Project | Stars | What It Does |
|---------|-------|-------------|
| **StepMania** | 2,000+ | Open-source DDR clone, 20+ year community. MIT license. Arrow-based, not camera. |
| **rhythmvision** | 34 | Body-controlled rhythm game, JavaScript, MediaPipe |
| **DanceVision** | 23 | Pose estimation + ML for dance proficiency assessment |
| **JustMoove** | 5 | Just Dance-style game with ML pose tracking for any video |
| **DanceOff** | 5 | Just Dance style, MediaPipe + OpenCV, Python |
| **MatchA-Dance** | 2 | Real-time pose matching with AI scoring, JavaScript |
| **DanceTrace** | 2 | AI dance game, 60 poses from 1-min video, TypeScript |
| **BBOY-coach** | 2 | AI breakdance analysis with pose estimation |

**Key insight:** Nobody has shipped a polished version. All are prototypes/hackathon projects. The technical challenges are solvable but the content pipeline (choreography + music) is what kills these projects.

---

## Architecture (Conceptual)

```
┌─────────────────────────────────────────────┐
│                DANCE GAME                    │
├─────────────────────────────────────────────┤
│                                              │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  │
│  │ Camera   │→ │ MediaPipe │→ │ Pose     │  │
│  │ Input    │  │ Pose Est. │  │ Compare  │  │
│  └──────────┘  └───────────┘  └────┬─────┘  │
│                                     │        │
│  ┌──────────┐  ┌───────────┐  ┌────▼─────┐  │
│  │ Audio    │→ │ BPM/Beat  │→ │ Scoring  │  │
│  │ Engine   │  │ Detection │  │ Engine   │  │
│  └──────────┘  └───────────┘  └────┬─────┘  │
│                                     │        │
│  ┌──────────┐  ┌───────────┐  ┌────▼─────┐  │
│  │ Choreo   │→ │ Reference │→ │ Visual   │  │
│  │ Database │  │ Poses     │  │ Feedback │  │
│  └──────────┘  └───────────┘  └──────────┘  │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │ 3D Avatar (mirrors player in         │    │
│  │ real-time via Kalidokit/MediaPipe)   │    │
│  └──────────────────────────────────────┘    │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │ Reference Avatar (shows target       │    │
│  │ choreography, player matches it)     │    │
│  └──────────────────────────────────────┘    │
│                                              │
├─────────────────────────────────────────────┤
│  Unity + MediaPipe Unity Plugin             │
│  Platforms: iOS, Android, (PC later)         │
└─────────────────────────────────────────────┘
```

---

## Choreography Pipeline: Video of Dancer → 3D Character

The choreography creation problem is solved by having real dancer friends perform, then converting their video to 3D animation via AI motion capture.

### The Pipeline

```
1. Film friend dancing (phone camera, 1080p, 60fps)
         ↓
2. Upload video to AI mo-cap service
         ↓
3. Download 3D skeleton animation (FBX/BVH)
         ↓
4. Import into Unity
         ↓
5. Retarget to game character (Unity Humanoid Avatar)
         ↓
6. Cleanup (foot sliding, jitter, occlusion artifacts)
         ↓
7. Ship as reference choreography in-game
```

### Step-by-Step

**Step 1: Film (trivial).** Phone camera, decent lighting, full body visible, plain background. The dancer should wear tight-fitting clothes (loose fabric confuses pose estimation). Film each move slowly first, then at full speed. Ideally front + side angles, but single camera works.

**Step 2: AI motion capture (trivial).** Upload the video. Get 3D skeleton animation back. These services handle the hard ML work:

| Service | Cost | Quality | Notes |
|---------|------|---------|-------|
| **Rokoko Vision** | Free (15s clips), $20/month for longer | Medium | Browser-based, webcam or video upload |
| **Plask Motion** | Freemium | Medium-High | Multi-person support, phone video OK |
| **Move.ai** | Free trial | High | Validated against pro Xsens mo-cap suits |
| **DeepMotion Animate 3D** | Freemium | Medium-High | Targets indie devs, UE5 retargeting docs |

Upload video, wait minutes, download FBX/BVH file. No 3D skills needed for this step.

**Step 3: Import into Unity (easy).** Drag FBX into Unity project. Unity's Humanoid Avatar system handles retargeting if both skeletons use standard humanoid rigs. Character models from Mixamo (Adobe, free) work out of the box.

**Step 4: Cleanup (this is where the work is).** AI mo-cap output will have artifacts:

| Artifact | What It Looks Like | Fix |
|----------|-------------------|-----|
| **Foot sliding** | Feet drift across floor instead of planting | IK foot pinning in Unity or Blender |
| **Jitter** | Small tremors in joints, especially hands/fingers | Smoothing filter on keyframes |
| **Occlusion errors** | Arm passes behind body, AI guesses wrong for 2-3 frames | Manual keyframe correction in Blender |
| **Floor clipping** | Feet go through the ground plane | Adjust root motion offset |
| **Proportion mismatch** | Dancer's body proportions ≠ character's proportions | Unity Humanoid retargeting handles most of this |

Time estimate: **1-2 hours of cleanup per 1 minute of choreography** when learning. Faster with practice. This is fiddly work, not conceptually hard.

### Filming Guide for Dancer Friends

Give this to your friends before filming:

1. **Clothing:** Tight-fitting, contrasting with background. No loose sleeves, scarves, or flowing fabric.
2. **Background:** Plain wall or open space. No clutter, no other people in frame.
3. **Lighting:** Even, bright. No harsh shadows. Natural daylight or well-lit room.
4. **Camera:** Phone at 1080p minimum, **60fps** if possible (Settings → Camera → Record Video → 1080p at 60fps). More frames = smoother capture.
5. **Framing:** Full body visible at all times, including feet. Leave 30cm margin on all sides.
6. **Two passes per move:** (a) Slow-motion demonstration — each move at half speed. (b) Full-speed performance.
7. **Two angles if possible:** Front-facing + 45-degree side angle. Single front-facing camera is the minimum.
8. **Floor:** Visible, flat, non-reflective. The AI needs to see where the floor plane is.

### Cost Per Choreography

| Item | Cost |
|------|------|
| Paying the dancer | Negotiated (Nepal rates: Rs 2,000-5,000 per session?) |
| Filming | $0 (phone camera) |
| AI mo-cap processing | $0 (Rokoko Vision free tier, 15s clips) or $20/month for longer |
| Character model | $0 (Mixamo free) |
| Cleanup time | 1-2 hours of your time per minute of dance |
| **Total per choreography** | ~$10-30 + your time |

Compared to Just Dance's cost of $10K-500K per song for professional mo-cap studios, this is 99.9% cheaper. The quality gap is real but acceptable for V1.

### The 80/20

Getting a 3D character **roughly** performing your friend's choreography: achievable in an afternoon.

Getting it to look **polished** (no foot sliding, smooth transitions, proper weight): requires real animation cleanup in Blender or Unity. This is the skill to learn.

---

## Progressive Training (The Differentiator)

Just Dance: here's a 3-minute choreography, try to keep up. Score at the end. Repeat.

This game:

**Level 1: Single Moves**
Learn individual moves in isolation. The reference avatar shows a single move (e.g., "the running man"). Your avatar mirrors your body. Overlay shows which joints are wrong. Repeat until your score is green. No music yet. Just the move.

**Level 2: Move Sequences**
Chain 2-3 moves together. Still at reduced speed. The game shows: "running man → body roll → step touch." You practice the transition between moves, which is where most beginners fail.

**Level 3: Half Speed with Music**
The full choreography plays at 50% speed with music. You follow along. Scoring is lenient (±200ms timing tolerance, gross body position only).

**Level 4: Full Speed**
Full choreography, full speed, strict scoring (±100ms, joint-angle precision).

**Level 5: Performance Mode**
No reference avatar. Just you and the music. Score based on accuracy AND expression (movement amplitude, confidence, smoothness). This is the "recital."

This is the same measure → show → progress philosophy, applied to dance.

---

## Feasibility Assessment

### What's Feasible Now
- ✅ Real-time pose estimation (MediaPipe, proven)
- ✅ Pose comparison algorithms (cosine similarity, DTW, well-documented)
- ✅ Unity + MediaPipe integration (2,300-star plugin)
- ✅ BPM/beat detection from audio (Essentia, proven in shipped games)
- ✅ 3D avatar mirroring (Kalidokit, 5,600 stars)
- ✅ Affordable motion capture for choreographies (Rokoko Vision free, Plask freemium)
- ✅ Royalty-free music for V1

### What's Hard but Solvable
- ⚠️ Scoring fast dance moves accurately (motion blur, occlusion)
- ⚠️ Making scoring feel "fair" to players (biggest UX challenge)
- ⚠️ Creating enough choreographies for launch (need 10-20 minimum)
- ⚠️ 3D character design and animation pipeline (learning curve if no Unity experience)

### What's Not Ready Yet
- ❌ AI-generated choreography at production quality (close, maybe 6-12 months)
- ❌ Full 3D body evaluation from monocular camera (depth estimation is approximate)
- ❌ Scoring floor work / heavy occlusion moves (breakdancing, etc.)
- ❌ Community choreography platform (needs infrastructure: upload, curation, moderation)

### Verdict
**Technically feasible with current tech.** The technical stack (Unity + MediaPipe + Essentia) is proven. The hard problem is content: choreographies and music. V1 can ship with 10-20 handmade choreographies over royalty-free music. Scaling beyond V1 requires either AI choreography or a community content platform.

**Time estimate:** 6-12 months for a polished V1 with 10-20 songs. This is 5-10x the scope of any other project in the queue. It requires learning Unity (C#), 3D animation pipeline, and game design patterns that don't exist in the React/web ecosystem.

**Risk:** This is the most ambitious project by far. The technical risk is moderate (the pieces exist). The execution risk is high (solo developer, new engine, content pipeline). The market opportunity is large if it ships.

---

## Revenue Model (When It Ships)

| Model | Price | Rationale |
|-------|-------|-----------|
| Free tier | $0 | 3-5 songs with full progressive training. Ads between songs. |
| Premium unlock | $9.99 one-time | All songs, all modes, no ads. Higher than Breathe because the production value is higher. |
| Song packs (later) | $2.99 per pack of 3 songs | Only after community proves demand. |
| Community mode (later) | Free | Users create/share choreographies. Retention driver, not revenue. |

---

## Team & Division of Labor

| Person | Owns | Skills |
|--------|------|--------|
| **Bipin** | Pose estimation, scoring algorithms, product design, content pipeline (filming dancers, AI mo-cap), music selection, UI/UX design | MediaPipe, TypeScript, product thinking, video production |
| **Unity Friend** | Game engine, 3D character setup, animation import/retargeting, cleanup, platform builds, shader/VFX | Unity, C#, 3D animation, Blender |
| **Dancer Friends** | Choreography creation, filming sessions | Dance (paid per session) |

This is a 3-role collaboration. Bipin doesn't need to learn Unity from scratch. The Unity friend doesn't need to learn pose estimation. The dancers don't need to know anything about tech.

---

## Product Roadmap

### Phase 0: Proof of Concept (2-3 weeks)
**Goal:** Prove one thing — can we score a dance move from a phone camera?

**Bipin does:**
- [ ] Set up MediaPipe Pose Landmarker in a test environment (web or native)
- [ ] Record himself doing 1 simple move (e.g., arms raised in a T-pose, then hands on hips)
- [ ] Extract the 33 landmark positions for the "correct" pose (the reference)
- [ ] Implement cosine similarity scoring: compare live camera pose against reference pose
- [ ] Output a score: 0-100% match, updating in real-time
- [ ] Test: does the score feel right? Does it go up when you match and down when you don't?

**Unity Friend does:**
- [ ] Set up a Unity project with the homuler/MediaPipeUnityPlugin (2,300 stars, MIT license)
- [ ] Get MediaPipe pose landmarks rendering in Unity (wireframe skeleton overlay on camera feed)
- [ ] Import a Mixamo character model
- [ ] Apply a simple animation to the character (T-pose → hands on hips)
- [ ] Render the reference character next to the camera feed

**Together:**
- [ ] Connect Bipin's scoring logic to the Unity project
- [ ] Play the reference animation, score the player in real-time, display score on screen
- [ ] **Decision gate:** Does it feel fun? Is the scoring responsive? Is latency acceptable (<100ms)?

**Deliverable:** A Unity app showing a 3D character doing a move on one side, your camera feed on the other, and a score updating in real-time. Ugly is fine. The question is: does the core mechanic work?

---

### Phase 1: Core Scoring Engine (4-6 weeks)
**Goal:** Build the scoring system that makes the game feel fair and fun.

**1a. Pose Comparison Pipeline (Bipin — 2 weeks)**
- [ ] Implement Procrustes alignment (normalizes for different body sizes/camera distances)
- [ ] Implement joint angle comparison (convert landmarks to bone angles — scale-invariant)
- [ ] Implement per-joint weighting (arms matter more for arm moves, legs for footwork)
- [ ] Implement timing tolerance (±100-200ms window — dancers shouldn't be penalized for being 50ms early)
- [ ] Build a DTW (Dynamic Time Warping) module for sequence scoring (not just frame-by-frame)
- [ ] Confidence filtering: ignore joints where MediaPipe confidence < 0.5
- [ ] Test with 5 different people of different body types — does the scoring feel fair for all?

**1b. Unity Game Shell (Unity Friend — 3 weeks)**
- [ ] Camera feed display (full or split screen)
- [ ] Reference character display (3D avatar performing the choreography)
- [ ] Player skeleton overlay on camera feed (optional: player's own 3D avatar via Kalidokit)
- [ ] Per-joint visual feedback: green (correct), yellow (close), red (wrong) on the player's skeleton
- [ ] Score display: current move score, running total, combo counter
- [ ] Basic UI: song select screen → gameplay → results screen
- [ ] Audio engine: play music, sync choreography animation to beat

**1c. Beat Detection (Bipin — 1 week)**
- [ ] Integrate Essentia (C++ with JS/Python bindings, MIT license) for BPM detection
- [ ] Build beat map extractor: input a .wav/.mp3, output timestamps of every beat
- [ ] Map choreography keyframes to beat timestamps
- [ ] Test: does the reference character move on beat?

**Deliverable:** A playable prototype with 1 song, 1 choreography, real-time scoring, visual feedback per joint, and a results screen. Still ugly. But playable and fair.

---

### Phase 2: Content Pipeline (3-4 weeks)
**Goal:** Film real dancers and get their choreography into the game.

**2a. Filming Sessions (Bipin + Dancer Friends — 1 week)**
- [ ] Pick the first dance style: **hip-hop basics** or **K-pop** (largest audience, clear standing moves, minimal occlusion)
- [ ] Source 5 royalty-free tracks (Epidemic Sound, Artlist, or independent artists)
- [ ] Brief dancers on filming requirements (see Filming Guide above)
- [ ] Film 5 choreographies (1 per song), 2 angles each (front + 45-degree)
- [ ] Film each choreography in 2 passes: half-speed demonstration + full-speed performance
- [ ] Also film individual move breakdowns (each distinct move isolated, 5-10 seconds each)

**2b. AI Motion Capture (Bipin — 1 week)**
- [ ] Upload all videos to Rokoko Vision (free for 15s clips) and/or Plask (freemium)
- [ ] Download FBX/BVH skeleton data for each choreography
- [ ] Compare quality between Rokoko Vision, Plask, and Move.ai — pick the best
- [ ] Export individual move segments as separate animation clips
- [ ] Document the pipeline: exact steps, settings, gotchas

**2c. Animation Cleanup & Import (Unity Friend — 2 weeks)**
- [ ] Import FBX/BVH into Blender
- [ ] Fix foot sliding (IK foot pinning)
- [ ] Smooth jitter (keyframe smoothing filter)
- [ ] Fix occlusion artifacts (manual keyframe correction where AI guessed wrong)
- [ ] Fix floor clipping (root motion offset)
- [ ] Retarget to game character in Unity (Humanoid Avatar system)
- [ ] Verify all 5 choreographies play correctly on the game character
- [ ] Segment each choreography into individual moves (for progressive training)

**Deliverable:** 5 songs with choreographies playing on a 3D character in the game. Each choreography segmented into individual moves.

---

### Phase 3: Progressive Training System (3-4 weeks)
**Goal:** This is the differentiator. Build the teaching system, not just the scoring game.

**3a. Move Library (Bipin — 1 week)**
- [ ] Catalog every distinct move across all 5 choreographies
- [ ] Name each move (e.g., "body roll," "step touch," "arm wave," "hip pop")
- [ ] Write a 1-line instruction for each ("shift weight to right foot, roll torso forward starting from chest")
- [ ] Define which joints matter most for each move (scoring weights)
- [ ] Set difficulty rating per move (1-5 stars)

**3b. Level System (Unity Friend — 2 weeks)**
- [ ] **Level 1: Single Move** — Reference avatar does 1 move on loop. Player mirrors. Score per attempt. No music. "Practice until green."
  - Show move name, instruction text, difficulty
  - Slow-motion toggle (0.5x, 0.75x, 1x speed)
  - Per-joint overlay showing which body parts are wrong
  - "Got it!" threshold: 3 consecutive attempts above 80% → move unlocked
- [ ] **Level 2: Move Sequences** — Chain 2-4 moves. Reduced speed (0.75x). Focus is transitions between moves.
  - Transition scoring: smooth vs. jerky between moves
  - Preview showing upcoming move (ghost animation)
- [ ] **Level 3: Half Speed + Music** — Full choreography at 0.5x speed with music playing at 0.5x pitch-corrected.
  - Lenient timing tolerance (±200ms)
  - Gross body position scoring (not joint-angle precise)
- [ ] **Level 4: Full Speed** — Full choreography, full speed, strict scoring (±100ms).
  - Combo system: consecutive good scores multiply points
  - Miss penalty: combo resets
- [ ] **Level 5: Performance Mode** — No reference avatar. Just you and the music. Camera records for playback.
  - Score on accuracy + expression (movement amplitude, smoothness, confidence)
  - Save recording for review / sharing

**3c. Progress Tracking (Bipin — 1 week)**
- [ ] Local storage: moves learned, levels completed, scores per song, streaks
- [ ] Progress screen: which moves you've mastered, which need work
- [ ] "Your Journey" visualization: first song attempted → latest achievement
- [ ] Personal best tracking per song per level

**Deliverable:** A complete progressive training experience for 5 songs. From learning individual moves → chaining them → performing full choreography at speed.

---

### Phase 4: Game Feel & Polish (3-4 weeks)
**Goal:** Make it feel like a GAME, not a tech demo. This is what separates shipped products from prototypes.

**4a. Visual Juice (Unity Friend — 2 weeks)**
- [ ] Particle effects on perfect moves (sparkles, light bursts)
- [ ] Combo counter with escalating visual intensity (fire, lightning at high combos)
- [ ] Score popups: "PERFECT!" / "GREAT!" / "GOOD" / "MISS" floating text
- [ ] Screen shake on big moves (subtle, not nauseating)
- [ ] Smooth transitions between screens (fade, slide, zoom)
- [ ] Character selection screen (3-5 Mixamo characters with different styles)
- [ ] Stage/environment backgrounds (simple 3D environments: dance studio, street, stage)
- [ ] Lighting that reacts to the beat (pulsing, color shifts)

**4b. Audio & Sound Design (Bipin — 1 week)**
- [ ] Sound effects: hit sounds on correct moves, combo sounds, level-up jingle
- [ ] Crowd cheering on high combos (optional, togglable)
- [ ] Audio ducking: music volume drops slightly during instruction text
- [ ] Beat-synced visual pulses (so the player FEELS the beat even without dancing)

**4c. UI/UX Polish (Both — 1 week)**
- [ ] Onboarding: first-time experience that teaches the 5-level system
- [ ] Camera permission flow with preview ("stand here, make sure full body visible")
- [ ] Calibration step: "do this pose" to verify tracking works before first song
- [ ] Settings: camera flip, music volume, SFX volume, haptics on/off
- [ ] Accessibility: colorblind mode for joint feedback (shapes instead of just colors)

**Deliverable:** A game that feels polished, responsive, and fun. Someone picking it up for the first time understands what to do in 30 seconds.

---

### Phase 5: More Content (2-3 weeks)
**Goal:** 10 songs minimum for launch. V1 needs enough content to justify a download.

- [ ] Film 5 more choreographies with dancer friends (can overlap with Phase 4)
- [ ] Process through AI mo-cap pipeline (should be fast now, pipeline is proven)
- [ ] Unity Friend does cleanup (faster now, experienced with the pipeline)
- [ ] Catalog new moves, set up progressive training levels for each song
- [ ] Consider a second dance style (if first style was hip-hop, add K-pop or Latin)
- [ ] Create a "Freestyle" mode: import any song, game does BPM detection, scores on beat-alignment and movement energy (no specific choreography needed)

**Deliverable:** 10 songs with full progressive training. Plus freestyle mode for user-supplied music.

---

### Phase 6: Platform & Launch (2-3 weeks)
**Goal:** Ship it.

**6a. Platform Builds (Unity Friend — 1 week)**
- [ ] iOS build (TestFlight)
- [ ] Android build (internal testing track)
- [ ] Performance profiling: maintain 30fps on iPhone 11 / Galaxy S20 or newer
- [ ] Battery optimization: pose estimation is CPU-intensive, need to test drain rate
- [ ] Camera resolution optimization (720p may be enough for pose estimation, saves battery)

**6b. Monetization (Bipin — 3 days)**
- [ ] AdMob integration: interstitial between songs, banner on menu screens. NEVER during gameplay.
- [ ] IAP: $9.99 one-time premium (all songs, no ads, all characters, all environments)
- [ ] Free tier: 3 songs with full progressive training
- [ ] Restore purchases logic

**6c. App Store Launch (Both — 1 week)**
- [ ] App name and icon design
- [ ] Screenshot generation (gameplay captures showing scoring, progressive training, results)
- [ ] App Store description with ASO-optimized keywords
- [ ] Privacy policy (camera usage disclosure — critical for App Store approval)
- [ ] Age rating (likely 4+ or Everyone)
- [ ] Submit to App Store + Google Play
- [ ] Prepare for review feedback (Apple may flag camera usage, need clear justification)

**6d. Demo Video (Bipin — 2 days)**
- [ ] Record yourself playing the game (screen recording + face cam)
- [ ] Edit in DaVinci Resolve: show the progression from Level 1 → Level 5 for one song
- [ ] Embed on project page on bipinrimal.com.np
- [ ] Post to YouTube, link in App Store listing

**Deliverable:** App live on iOS and Android. 10 songs. Project page on site with video demo.

---

### Phase 7: Post-Launch (Ongoing)
**Goal:** Growth and community.

- [ ] Community choreography uploads (users film themselves, submit as challenges)
- [ ] Curation system: voting/rating for community choreographies
- [ ] Leaderboards per song
- [ ] Social sharing: "I scored 97% on [song]" card with your avatar's best moment
- [ ] Additional dance styles: Latin, Bollywood, contemporary, traditional Nepali
- [ ] Apple Watch integration (heart rate, calories burned — positions as fitness too)
- [ ] AI choreography via EDGE (when production-ready)
- [ ] Multiplayer mode: dance battle, split screen, take turns

---

## Timeline Summary

| Phase | Duration | Depends On |
|-------|----------|-----------|
| **Phase 0: Proof of Concept** | 2-3 weeks | Nothing. Start here. |
| **Phase 1: Core Scoring Engine** | 4-6 weeks | Phase 0 succeeds |
| **Phase 2: Content Pipeline** | 3-4 weeks | Can overlap with Phase 1b |
| **Phase 3: Progressive Training** | 3-4 weeks | Phase 1 + Phase 2 |
| **Phase 4: Game Feel & Polish** | 3-4 weeks | Phase 3 |
| **Phase 5: More Content** | 2-3 weeks | Can overlap with Phase 4 |
| **Phase 6: Platform & Launch** | 2-3 weeks | Phase 4 + Phase 5 |
| **Phase 7: Post-Launch** | Ongoing | Phase 6 |

**Total: ~20-27 weeks (5-7 months) with two people working in parallel.**

With a Unity friend handling the engine and 3D work while Bipin handles pose estimation, scoring, content pipeline, and product design, the timeline compresses significantly from the original 9-15 month solo estimate.

**Critical path:** Phase 0 (proof of concept) is the gate. If the core mechanic (camera → score a dance move → feels fun and fair) doesn't work, nothing else matters. Spend 2-3 weeks proving this before committing to anything else.

---

## Decision Gates

| Gate | Question | If No |
|------|----------|-------|
| **After Phase 0** | Does real-time pose scoring feel responsive and fun? | Reconsider the approach. Maybe accelerometer-based like Just Dance is actually better. |
| **After Phase 1** | Does scoring feel FAIR across different body types and distances? | Invest more time in Procrustes normalization and joint weighting. Don't proceed with unfair scoring. |
| **After Phase 2** | Does the AI mo-cap pipeline produce usable choreographies? | Need higher-quality mo-cap (Rokoko suit at $2-3K) or find a friend with access to a mo-cap lab. |
| **After Phase 3** | Is the progressive training actually more fun than just doing full choreography? | Maybe the levels are unnecessary. Test with 5 non-dancers. If they prefer "just play the song," simplify. |
| **After Phase 4** | Would you pay $9.99 for this? Show it to 10 people. | More polish needed, or the concept doesn't hold. Honest assessment before investing in launch. |

---

## Skills Required (Updated with Team)

| Skill | Who | Status |
|-------|-----|--------|
| MediaPipe / pose estimation | Bipin | ✅ Built Stage Simulator |
| Scoring algorithms (cosine similarity, DTW, Procrustes) | Bipin | 🟡 Needs implementation, math is documented |
| Unity / C# | Unity Friend | ✅ Existing skill |
| 3D animation / Blender | Unity Friend | ✅ Existing skill |
| Game design / UX | Both | 🟡 New for both, learn by doing |
| Beat detection (Essentia) | Bipin | 🟡 Integration work, library is proven |
| Motion capture pipeline | Bipin | 🟡 Rokoko Vision/Plask are turnkey |
| Choreography | Dancer Friends | ✅ They dance, we film |
| Video production / demo | Bipin | ✅ DaVinci Resolve experience |
| App Store / launch | Both | 🟡 Bipin has done this for other apps |

---

*Last updated: 2026-03-15*
*Status: Research complete. Ready for Phase 0 when team is assembled.*

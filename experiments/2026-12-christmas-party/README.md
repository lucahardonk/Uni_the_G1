# Experiment Log — Christmas Party Live Demo (Dec 20, 2026)

A real-world, unscripted public demonstration of **Uni (Unitree G1)** interacting with guests during a crowded Christmas party.

---

## Objectives

1. Test humanoid expressiveness and stability in front of a live audience through dance routines.
2. Evaluate live voice-based human–robot conversation in an uncontrolled, noisy indoor environment.
3. Observe how the robot's **knowledge-graph memory** expands in real time while meeting and talking with multiple guests.

---

## What Worked Well

- **Live Dance Routines:** Uni performed humanoid dance sequences reliably in front of the crowd, immediately drawing engagement and breaking the ice with guests.
- **Conversational Interaction & Knowledge-Graph Memory:** Guests were able to speak directly with Uni, and the robot actively expanded its knowledge-graph memory based on the conversations it held during the evening.

---

## Real-World Bottlenecks Observed

Bringing a conversational humanoid out of a quiet lab and into a lively party exposed clear, actionable engineering bottlenecks:

1. **Heavy Background Crowd Noise:** Ambient chatter and party noise degraded speech capture and made it difficult to cleanly isolate the active speaker's voice.
2. **Overly Long Transcriptions / Translations:** Because background speech bled into the microphone input, the speech pipeline captured and translated excessively long text segments instead of concise turns.
3. **High End-to-End Response Latency:** Long transcripts combined with inference overhead resulted in noticeable delays before Uni replied, breaking the natural rhythm of live conversation.
4. **Multi-Speaker Conversations:** When multiple people spoke around the robot at once, tracking who was speaking and keeping conversational context separated became unreliable.

---

## Next Engineering Milestones

Based on the field observations from this demo, the next iteration focuses on three upgrades:

- [ ] **Low-Latency Local AI Pipeline:** Migrate conversational inference to a fast local AI stack to cut end-to-end turn latency and make dialogue feel natural.
- [ ] **Aggressive Background Noise Filtering & VAD:** Improve voice activity detection (VAD), directional/beamformed audio capture, and noise suppression to prevent crowd chatter from polluting transcripts.
- [ ] **Multi-Speaker Conversation Tracking:** Add speaker diarization and turn-segmentation so Uni can distinguish and follow multiple people during group conversations.

---

## Photos & Videos

> Media assets will be placed in [`media/`](media/) and embedded below once curated.

<!-- Uncomment and update filenames after uploading to experiments/2026-12-christmas-party/media/ -->
<!--
### Photos
![Uni dancing at the Christmas party](media/uni_christmas_dance.jpg)
![Uni talking with guests](media/uni_christmas_conversation.jpg)

### Videos
- [Live Dance Demo](media/uni_christmas_dance.mp4)
- [Live Conversation Clip](media/uni_christmas_chat.mp4)
-->

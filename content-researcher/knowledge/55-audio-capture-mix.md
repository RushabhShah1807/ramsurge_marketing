# 55. Audio: Mixing Music, Dialogue and Levels
R1. How to keep voice clear over music, read the audio meter, and automate ducking in an editor.
R2. Built from 5 reels (3 transcribed, 2 caption-only) found on Instagram in April to December 2026, checked against transcripts.
R3. Creator methods are marked as theirs; none were measured.

## 1. Why music buries the voice
R4. A reel (15,017 likes) says that when an editor drops in background music, the music stays at its own level and the dialogue is never matched to it, so the cut sounds unprofessional.
R5. The reel's fix is a Premiere Pro effect on the music track, found by searching "mastering" in the effects panel.
R6. It does not name the effect's exact settings, so check the level by ear.

## 2. Read the meter, not the ear
R7. A reel (18,466 likes) treats the audio meter as the tool to trust.
R8. Its three rules: dialogue should sit around minus 6 dB as a safe peak reference; if the meter climbs above zero on a loud moment, lower the gain or put a hard limiter on the track; and check the meter, not only your ears.
R9. The minus 6 dB figure is the creator's reference point, not a broadcast standard.

## 3. EQ the music, not only the volume
R10. A reel (3,903 likes) says turning the music down is not enough: the talk still competes with it.
R11. The fix is an EQ on the music track, done in the Fairlight mixer in the free version of DaVinci Resolve.
R12. The transcript describes the path to the mixer; the exact EQ bands are not given.

## 4. Automate ducking
R13. A reel (6,375 likes) explains ducking (lowering the music under speech) and how to automate it in Resolve.
R14. Label the dialogue and music tracks, open the dynamics on the music track in Fairlight, and key it from the dialogue so the music drops when someone speaks.
R15. The reel says this replaces manual keyframing.

## 5. Premiere's built-in match
R16. A reel (15,174 likes, no speech) says to select all vocal clips, open Essential Sound and press Auto-Match.
R17. The caption calls it the way to get a perfect vocal mix.
R18. Auto-Match is a starting point; listen to the result on phone speakers before you post.

## Checks
R19. Set dialogue first, then the music under it.
R20. Watch the meter for peaks above zero; fix them before you export.
R21. Listen on phone speakers with the sound on, because that is how most reels are heard.

## Expert depth (researched 2026-12-05)

### Capture: get it right at the source
R22. Microphone choice: a lavalier for talking heads and movement; a shotgun just out of frame for a cleaner, more natural tone; a dynamic microphone close to the mouth in an untreated room, because it picks up less of the room.
R23. Distance: keep it consistent. Changing the distance changes tone and level, which is hard to fix later.
R24. Room: soft furnishings, curtains and a rug reduce echo more than any plug-in. Avoid bare rooms and corners.
R25. Levels: leave headroom so loud words do not clip. Recorders with 32-bit float give more room for error; on other recorders, set the level so the loudest words stay clearly below full scale.
R26. Backups: record a second source (the camera's audio or a second recorder) for anything you cannot redo.

### Mix: a simple voice chain
R27. High-pass filter to remove rumble below the voice; light noise reduction; EQ to remove boxiness and add clarity; a compressor to even the level; a de-esser for harsh "s" sounds; a limiter to catch peaks.
R28. Music under speech: keep it well below the voice and duck it further when someone talks. If you have to strain to hear a word, the music is too loud.

### Loudness targets
R29. EBU R 128 sets a broadcast target of -23 LUFS average programme loudness (primary).
R30. Spotify normalises music to -14 LUFS integrated, measured to ITU 1770, and recommends a true peak no higher than -1 dBTP, or -2 dBTP for masters louder than -14 LUFS (primary).
R31. Instagram, TikTok and YouTube Shorts do not publish a social-video loudness target that we could find. Many editors deliver around -14 LUFS integrated with a -1 dBTP ceiling as a practical choice; treat that as practice, not a platform rule.

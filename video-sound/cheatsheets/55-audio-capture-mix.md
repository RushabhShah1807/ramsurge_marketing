# 55 Audio: Mixing Music, Dialogue and Levels — cheat sheet
Summary: Keep voice clear over music: why music buries dialogue, reading the meter, EQ on music, automated ducking in Resolve, Premiere's Auto-Match, phone-speaker checks, capture (mic choice, distance, room, headroom, backups), a simple voice chain and loudness targets.
Full guide: knowledge/55-audio-capture-mix.md (rules R1–R31)

## Ground rule
- Creator methods unmeasured. [R3]

## Creator fixes
- Music left at its own level, dialogue never matched = unprofessional (15,017 likes); fix = Premiere Pro effect found by searching "mastering" in effects panel; no settings given → check by ear. [R4–R6]
- Trust the meter (18,466 likes): dialogue peaks around minus 6 dB (creator's reference, not broadcast standard); above zero on loud moments → lower gain or hard limiter; check meter, not only ears. [R7–R9]
- EQ the music, not only volume (3,903 likes): Fairlight mixer, free DaVinci Resolve; exact bands not given. [R10–R12]
- Ducking = music lowered under speech (6,375 likes): label dialogue + music tracks, dynamics on music track in Fairlight, keyed from dialogue → replaces manual keyframing. [R13–R15]
- Premiere (15,174 likes, no speech): select vocal clips → Essential Sound → Auto-Match ("perfect vocal mix" per caption); starting point, listen on phone speakers. [R16–R18]

## Checks
- Dialogue first, music under it; fix peaks above zero before export; listen on phone speakers, sound on. [R19–R21]

## Capture
- Lavalier for talking heads/movement; shotgun just out of frame = cleaner, natural; dynamic close to mouth in untreated rooms (less room). [R22]
- Consistent distance (tone + level hard to fix later). [R23]
- Soft furnishings, curtains, rug > any plug-in; avoid bare rooms + corners. [R24]
- Headroom: 32-bit float recorders forgive more; else loudest words clearly below full scale. [R25]
- Second source (camera audio/second recorder) for anything you can't redo. [R26]

## Voice chain
- High-pass (rumble) → light noise reduction → EQ (boxiness out, clarity in) → compressor → de-esser (harsh "s") → limiter (peaks). [R27]
- Music well below voice, ducked further during talk; straining to hear a word = too loud. [R28]

## Loudness
- EBU R 128: -23 LUFS broadcast programme loudness (primary). [R29]
- Spotify: -14 LUFS integrated (ITU 1770), true peak ≤ -1 dBTP, or -2 dBTP for masters louder than -14 LUFS (primary). [R30]
- Instagram, TikTok, YouTube Shorts publish no social target; ~-14 LUFS integrated with -1 dBTP ceiling = practice, not platform rule. [R31]

## Context only (not rules)
R1, R2

# Hush Cap

A volume buddy for the classroom projector. Hush Cap listens to the room's loudness (nothing is recorded or saved) and reacts:
peeks up when it's getting loud, gets grumpy when it's too loud, has a full meltdown when it's way too loud, and says thank you when the room calms down.

Play: https://ostromaj.github.io/hush_cap/

- Settings: sensitivity slider and "Set from room" calibration.
- Quiet-streak timer and meltdown counter.
- 6 strikes = jump scare. Every 2 seconds the meter is over the white line = 1 strike (staying loud keeps adding strikes). Test it from Settings.
- Test bonus: 30 quiet seconds = +0.10, then each quiet minute adds a bit more (up to +0.30), max +2.00 after 9.5 quiet minutes. Too loud restarts the countdown; earned points stay. "New class" in Settings resets it.
- Original character and voice.
- Teacher mode (Settings, passphrase): unlocks Parrot mode — when it gets too loud, Hush Cap repeats the last thing he heard, unless it fails his school-appropriate check. Teacher mode is never remembered; it locks on every reload.
- Privacy: the loudness meter runs in the browser. Parrot mode uses on-device speech-to-text only (Chrome's local mode) and on-device voices only; if a computer can't do that, Parrot stays off. No audio or words are recorded, saved or sent anywhere.

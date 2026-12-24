HAUNTED SALVATION - standalone game, first build (carve-out from Buried Recollections)
Built December 12, 2026. Not published.

Source: Buried Recollections artifact, version 1797051960-3898.
What changed from Buried Recollections:
- Only Haunted Salvation (playable) and Salvation's Bell Tower (coming soon) are in the level list.
- Derelict Estate, Those Who Stayed, Below Stairs and deathmatch are left out, with their sounds and music.
- Haunted Salvation now starts with the pistol and shotgun (30 shells); the other weapons are picked up in the level.
- Saved settings use their own storage names (hsg...), so they don't mix with Buried Recollections.
- Help page: other levels, deathmatch and their console commands removed. The sound credits paragraph is still the full Buried Recollections list.
- Offline bundles rebuilt: sounds/bundle.js, sounds/bundle2.js, sounds/music/bundle2.js, nm_sounds/bundle.js.

Update, December 12, 2026: Beneath Salvation added as Part Two (playable, after the hidden Bell Tower).
- Level, its boss (the Heart of Salvation), room settings, stone stair steps and help text restored from the set-aside zip.
- Left out u_prayback (the backwards prayers, likely made from a demon voice); its 2 sound spots are removed.
- Added sounds: y_cavedrip, u_bonechoir, u_bellsunk, u_bowlrev, u_river, u_rainup, u_heart, u_ghostly (set-aside zip) and s_tectonic, bones03, d_open2, c_bell3, u_dead (copied from Buried Recollections).
- Help credits added for the Gavin Mogensen ghostly ambience, the u_6zknalnd8g drone and the Zeno Sounds cave drip.
Files now: 239 of the 512 limit.
Not yet added: the reimagined voices and the 11 Pixabay ghost/whisper sounds.

Update, December 12, 2026 (nave, balcony and sacristy rework):
- Salvation's Bell Tower is now playable (no longer "coming soon"). Level order: Haunted Salvation, Salvation's Bell Tower, Beneath Salvation.
- Fixed a gap in the level list left by the Beneath Salvation step, which would have stopped the game moving on to it.
- Haunted Salvation's nave, balcony and sacristy walk redrawn: west door, straight up the center aisle to the altar (one step up at the chancel), north door, back down the north aisle, gallery stair up, the balcony in one straight run, back stair down into the sacristy, then the ossuary stair as before. 9 turns instead of dozens. The level is now 303 steps (was 381); the ossuary and crypt are unchanged.
- In those three areas: all ambient sounds, the four swinging crosses and the room background beds removed; only the 4 rain windows (moved onto the new walk), the thunder and the big thunderclap remain. All enemies, weapons and pickups there removed. No sound files were deleted.
- Crypt checkpoint, area steps, thunderclap timing and rain levels adjusted to the new length.

Update, December 12, 2026 (bigger nave and balcony):
- Nave walk lengthened from 92 to 128 steps (center aisle and north aisle each about 60 steps), balcony from 63 to 89 steps, sacristy 23 steps. Same 9-turn layout. Level is now 367 steps.
- More echo: nave reverb 0.36 to 0.5 with echo 0.25, balcony reverb 0.3 to 0.42 with echo 0.15.
- Rain windows moved to the new walk (nave 2, balcony 2). Checkpoint, areas, thunderclap timing and rain levels adjusted.

Update, December 12, 2026 (nave atmosphere, first pass):
- New sound sounds/w_ghostwind.mp3 = u_xg7ssi08yr-ghost-362047.mp3 (Ghost, LoLa Joy, Pixabay), unchanged. Plays as a continuous wind from the west door up the center aisle to the chancel step, moving just ahead of you.
- At the chancel step (the altar entry) one thunderclap plays once, picked at random from sm_thunder, g_thunder, gr_thunder and gr_strike.
- The once-per-play big thunderclap now comes only after step 70, so it can't land on top of the altar thunderclap.
- Credit added to the help page. Sound bundle updated.

Update, December 12, 2026: the nave and altar room music (mephisto) is turned off at Dave's request, leaving the room silent until a new track is made. The mephisto file is still in the game files.

Dec 12 (later): balcony whispers and altar crosses
- Balcony: freesound_community "Whispers" (Pixabay 6030), copied unchanged as sounds/w_ghostwhispers.mp3, plays as a continuous loop directly over the player's head along the middle of the balcony. Starts at step 143 (15 steps in) and fades out over steps 196 to 202 (about 15 steps before the sacristy door). Credited on the help page.
- Altar area: two swinging crosses over the aisle between the chancel step and the north door, at (59,16) step 57 and (63,16) step 61, a third and two thirds of the way across. Same sounds as the original game's crosses: x_swing1 to x_swing3 for the swoosh, x_rope1 to x_rope3 for the rope creak (x_swing files copied from Buried Recollections; they had been left out of the first carve).
- Engine fix: levels with swinging objects now always load the rope and swing recordings, so the rope creak never falls back to a synthesized creak.

Dec 12 (evening): four new Pixabay sounds
- Swinging crosses now use Swoosh 015 (Universfield, Pixabay 383769) as sounds/x_swoosh1.mp3 and Free Swoosh (DRAGON-STUDIO, Pixabay 487669) as sounds/x_swoosh2.mp3, picked at random on each pass. Both are copied unchanged. The rope creaks stay as they were.
- The old x_swing1 to x_swing3 are kept, because the Bell Tower's swinging censers and bells still use them.
- Big River (Jurij/SoundReality, Pixabay 392040) as sounds/w_bigriver.mp3 and dripping water in cave (solarmusic, Pixabay 114694) as sounds/hs_cavedrip.mp3. Both are added unchanged and loaded, with no placement yet.
- All four are credited on the help page.

Dec 12 (evening): Beneath Salvation wrappers
- The drowned stair: hs_cavedrip (solarmusic, Pixabay 114694) plays as a room-wide wrapper, like the Art Gallery's, at gain 1.3. It is not positioned in space.
- The river of names: w_bigriver (Jurij, Pixabay 392040) plays as a room-wide wrapper at gain 0.35. The file is about 15 dB louder than the cave drip, so its gain is lower.
- Unlike the Art Gallery, neither has a step-by-step volume fade or a slow fade-in. Each starts on entering its area and stops on leaving, with a 30 ms ramp only so it doesn't click. Each loops continuously at a steady level.
- Existing sounds in those areas are unchanged (Zeno's y_cavedrip, tunnel rain and droplets on the drowned stair; u_river, b_water and the ghostly ambience in the river of names).

Dec 12 (evening): male long groan (freesound_community, Pixabay 46045), copied unchanged as sounds/hs_groan.mp3. Loaded and credited, not placed yet (on hold, possibly for a heretic groan).

Dec 12 (evening): the Bishop of Suffering (Beneath Salvation)
- New elite enemy, map letter G, at the end of the sunken bells: (38,8), step 165. The hellhound at (35,8), step 162, was removed so there is a quiet stretch before him.
- 900 health on Normal and Bedlam. 540 on Easy, from the level's existing Easy boss scaling of 0.6.
- Elite, not a boss: he doesn't seal the exit or start boss music. He says his wake line and calls out his health at 75, 50, 25 and 10 percent.
- No ranged attack. He strikes the Crosier of the Damned every 13 to 16 seconds on Easy, 9 to 12 on Normal and 7 to 10 on Bedlam. Strikes alternate between 2 zombies and a zombie plus a pinky. Bedlam adds one more. At most 4 of his creatures are alive at once (5 on Bedlam). They rise within 3 tiles of him, on the player's side.
- At 60 and 30 percent health he makes a heavier strike: 2 pinkies and a zombie.
- Melee swing for 12 to 20 damage when you're next to him. He walks slowly and stays within 3 tiles of his spot.
- When he dies, all his creatures die with him.
- Sounds: hymn cc_choir (idle), sight priest03, pain hs_groan. The crosier strike is a silent placeholder named hs_crosier: drop in sounds/hs_crosier.mp3 and add it to SAMPLE_NAMES. The death sound is still to come. He has no computer-made voice, swipe or summon sounds.
- The first strike says "The Bishop strikes his crosier, and the damned rise!"
- Tested with god mode and autoplay weapons. Wake line, strikes, spawn cap, health callouts and death all work, with no errors.

Dec 12 (evening): crosier strike sound
- 052256_Cracking Earthquake (cracking soil, cracking stone), by freesound_community (Pixabay 86770), copied unchanged as sounds/hs_crosier.mp3 (12.0 s, not clipped). It plays from the Bishop's position on every crosier strike, including the 60 and 30 percent strikes. Credited on the help page. Tested: it plays on each strike, with no errors.

Dec 12 (late): the Bishop's sight sound
- DRAGON-STUDIO "Ghost Whisper" (Pixabay 351569), lowered about 6 semitones, top end cut, low end lifted and given a stone echo (Dave approved the sample), saved as sounds/hs_bishop_sight.mp3 (14.8 s, the whole whisper with its echo tail). It replaces priest03 as the Bishop's sight sound, at gain 2.4. Credited on the help page. Tested: it plays when he sees you.
- Pain sound samples cut from Dark Torture Machine EFX (Craig Dodge, Pixabay 622059) are waiting for Dave's OK. Until then his pain sound is still hs_groan.
- Approved: the two pain sounds are in the game as sounds/hs_bishop_pain1.mp3 and sounds/hs_bishop_pain2.mp3, picked at random, replacing hs_groan as his pain sound. hs_groan stays in the files, unplaced. The Craig Dodge credit is on the help page. Test fight: the pain sounds played 4 times, the groan never played, he went down, and there were no errors.

Dec 12 (late): the Bishop's death and attack sounds (Dave approved the samples)
- Death: AlesiaDavina's "Sharp Ghost Breath Sound Effect - Eerie Female Gasps" (Pixabay 540883), with the same dark treatment as his sight sound, saved as sounds/hs_bishop_death.mp3 (27.5 s, the whole recording with its echo).
- Attack (his close-range crosier swing): Diego Nasc (Yarzur_ofc) "Sfx28 - Attack" (Pixabay 338386), with the same dark treatment and raised 13 dB, saved as sounds/hs_bishop_attack.mp3 (9.0 s). It won't overlap itself: the next swing's sound waits until the last one has finished.
- Both are credited on the help page.
- Tested: in a fight, the death sound played as he fell. In a debug copy that made him walk up to the player, the swing sound played. No errors in either.
- He now has no placeholder sounds left.
- Swing hit: SoundReality (Jurij) "Hit Windy Thud" (Pixabay 399086), boosted 10 dB with only its sharp peak held back, saved as sounds/hs_bishop_thud.mp3 (6 s, uncut). It plays at gain 2.0 when his crosier swing lands, in place of the engine's built-in bite thud (other enemies keep theirs). Credited on the help page. Tested in a debug copy that brought him into melee range: it played on all 4 hits, with no errors.

Dec 13: Auto-turn at walls is now off by default for all three levels (Dave). The setting is still in Options, and the help page says so.

Dec 13: Sacristy populated (first area of the build, area by area; the nave and balcony stay empty for now, per Dave)
- Zombie at (84,16), step 220, at the foot of the back stair.
- Shells (8) at (82,19), step 225.
- Pinky at (79,19), step 228. Pinky at (74,19), step 233.
- Grenade launcher with 5 grenades at (71,21), step 238, just before the ossuary stair. The crypt's grenades and rockets are useful now: the grenades with this launcher. The rockets still need a rocket launcher.
- Tested on Normal with god mode and autoplay weapons: all three enemies came, the shells and launcher were picked up, the player lost about 43 health, and there were no errors.

Dec 13: Ossuary populated (steps 240-297), per Dave's approved plan
- Layout unchanged: stair down 240-248, bone hall 248-273, short stair up 273-280, upper passage with the reliquary lock at 281, walk to the crypt door 287-297. Three one-cell alcoves cut into the bone walls at (81,32), (87,30) and (101,23).
- Wind (Dave's wind rule: existing file, at least two hallway lengths): w_cold plays as one continuous run from the top of the stair (240) through the stair and the first stretch of the bone hall, two steps behind the player, and cuts with the whispers at 255.
- Whispers: "015922_Whispers, 'Schizophrenic' or Ghost-like voices" (freesound_community, Pixabay 56253), copied unchanged as sounds/gw_bonewhispers.mp3. Two copies, one along each wall of the hall (offset 45 s so they don't match), fade in at 248 and cut out completely at 255.
- The muffled choir (y_choirverb) is removed. The ossuary's synthesized "crypt" room hum is also removed (Dave's no-synthesized-room-sounds rule), so 255-258 is silent apart from the music. Breathing, dripping, chains and bones are kept.
- Step 258: "I SEE YOU - Creepy Ghost Whisper" (DRAGON-STUDIO, Pixabay 401711), copied unchanged as sounds/hs_iseeyou.mp3, plays close at the player's right ear as an imp bursts from the alcove at (81,32).
- Step 264: a lost soul shrieks out of the alcove at (87,30), just past the hell knight.
- Step 287: an imp drops out of the alcove at (101,23), behind the player, just after the reliquary lock.
- New engine feature "ambush": alcove enemies don't exist until the player reaches their step, then appear awake, so gunfire and idle sounds can't give them away early.
- Removed: lost soul at 245, heretic at 254, cells at 283. The BFG at 285 is now the double-barrel shotgun. Kept: hell knight 263, shells 266, medkit 271, lost soul on the upper stair 277.
- Help page: new credits and an ossuary description.
- Tested on Normal with autoplay weapons from step 239: all three ambushes fired at 258, 264 and 287, the whisper and wind runs started and stopped on cue, the player lost 40 health (25 back from the medkit), and there were no errors.

Dec 13: Crypt built (steps 297-367), boss swap, and new level order (Dave approved)
- Level order is now Haunted Salvation, Beneath Salvation, Salvation's Bell Tower (the end of the story). Beneath Salvation is a distorted nightmare; the Bell Tower is the return to the real church.
- Boss: the Drown Bellman (map letter H) replaces the shambler at (111,30). His demon laugh sample is removed (demon sounds are set aside); he uses the FreeDOOM baron voice for now.
- Boss death scene (level field bossPull): when he dies, movement locks and damage stops. After 2.2 s "The crypt floor splits open beneath you!" and Cracking Earthquake (hs_crosier, freesound_community, Pixabay 86770, the whole 12 s) play at the player. About 60 percent of the way through, p_woosh and "The earth swallows you..." play. When the earthquake ends, the game goes straight into Beneath Salvation with your weapons, ammo and health. There's no level-complete stats screen. The rock sound is provisional until Dave picks it.
- Heretics (EN.P, all levels) now use hs_groan (male long groan, Pixabay 46045) in place of the demon growl01.
- Crypt sounds, all copied unchanged into bundle2.js:
  gw_ghostsing (AlesiaDavina, Ghostly Singing, 188635): one continuous run from the crypt door to the boss, always 12 steps ahead along the route, rising from 0.35 to 1.1 gain.
  gw_candle (David Smith/creative_spark, Crackling Candle, 246756): two tombs in the tomb hall at (115,22) and (121,22), heard within 3 steps.
  gw_ghost1 (LoLa Joy, Ghost 1, 381980): overhead, steps 322-331, fading in and out.
  gw_tombghost (freesound_community, ghost, 6979): once from inside the sealed tomb at (128,31), step 333.
  gw_earwhisper (DRAGON-STUDIO, Creepy Ghost Whisper, 410564): once at the player's ear at step 345.
- Removed: the random ghost01, ghost03 and ghost04 moans in the crypt. Torches, tunnel rain and stone grinds stay. No wind in the crypt.
- The 2 crypt rocket pickups are now grenades (there's no rocket launcher yet).
- Intros and help rewritten for the new order (drafts, to be confirmed by Dave).
- Tested on Normal with autoplay weapons from step 218: every crypt sound played on its step, the scene played, and Beneath Salvation started. The Drown Bellman fight was hard: the player went from 67 health to one "would have died" near the end. There were no errors.

Dec 13: Rock break sound (Dave's pick)
- "Rock Cinematic" by LordSonny (Pixabay 161648), copied unchanged as sounds/hs_rockbreak.mp3 (6.4 s, MP3 already, not clipped). It replaces Cracking Earthquake in the Drown Bellman's death scene, at gain 1.6. Cracking Earthquake stays the Bishop's crosier strike. The scene now lasts about 9 s. Credited on the help page. The original upload is also saved in project files as lordsonny-rock-cinematic-161648.mp3.

Dec 13: Nave and balcony populated (Dave: "heavy and foreboding", Derelict Estate-like opening but not the same)
- Intros approved and in. Beneath Salvation's intro and help entry no longer say "part two".
- Opening: 1 s in, the west door (castle_door) slams shut behind you; 3 s after step 4 the tower bell (c_toll) tolls once, far off.
- Nave pews: creaks (hs_creak1, hs_creak2, cc_creak, picked at random) from the pews at steps 14, 30 and 50. At 18 and 38 a pew creaks loudly, and at 20 and 40 a zombie rises out of a pew alcove at (22,17) and (42,15) (ambushes). Shells at 30.
- Altar: choir benches creak at 58 and 64 (same creak sounds), between and around the swinging crosses. Wind, thunderclap and crosses are unchanged.
- North door fight: two shotgunners at (60,13) and (57,13) and a zombie at (53,13) come down the north aisle as you turn the corner at 67.
- North aisle: a hymnal turns its pages (hs_page1-3) at 88, an imp at 95, the nailgun at 100, a medkit at 110, and a shotgunner at 120 by the gallery stair.
- Balcony: the floor groans (cc_creak) as you step on at 134, and a chandelier (chandelier, chandelier2) creaks over the nave below at about 157. In the gallery-seat alcoves: imp 150, shotgunner 165, imp 180, shotgunner 195, imp 197 (opposite side). Health bonus 157, a hidden medkit in a seat alcove at 170 (43,8), nails 175, shells 185. An ambush imp comes out of the alcove at (78,8) at 205.
- No new wind and no new sound files; all sounds already in the game.
- Tested on Normal with autoplay weapons from the west door to the ossuary stair: every ambush and sound fired, and the player reached the ossuary with 46 health (it lost 54 overall, mostly to the sacristy pinkies). There were no errors.

Dec 13: Safety text removed and age rating lowered (Dave)
- Removed from the start page and help page: the 988 / Crisis Text Line / findahelpline text, the "Need to talk to someone?" section, the scene-warning console command and reset text, and the scene-warning credit clause (that scene isn't in this game).
- Age rating is now "13 and up: horror and fantasy gun violence against monsters, and their cries of pain. No adult content." It was 17+.

Dec 13: Navigation guidance fix, and the crypt boss reworked (Dave, after his test)
- Bug: turn cues (wind gust, metronome or pulse in the ear at turns), wall echoes, alcove chimes and sidestepping into alcoves only run on levels marked "echoes", and none of the three levels had that mark, so the guide sound did nothing whatever it was set to. All three levels now have echoes:true. Tested in each level with autoplay weapons: turn cues, echoes, next-hallway taps and confirm chimes all fire.
- Boss entrance (level field bossRise): the Drown Bellman isn't in the crypt at the start. At step 352, about 15 from the exit, Rock Cinematic (hs_rockbreak) plays very loud at the player (gain 3.0), the player is thrown back 4 squares along the route (to 348), and PhatPhrogStudio's "Demon Spirit Voice - Ghost Whispers & Muttering" (Pixabay 496706, copied unchanged as sounds/gw_spiritwind.mp3, played loud at gain 5 because the file is very quiet) rushes past from in front to behind. 1 s after the push he appears at (119,24), the hole, awake. His sight sound is the stock FreeDOOM voice until Dave records one: add it as vs:{sight:['name',gain]} on EN.H and to SAMPLE_NAMES.
- If the player gets past him alive, reaching step 357 throws them back to 355 with "The Drown Bellman must fall first."
- After he dies (level field suckIn): at step 357, about 10 from the exit, a loud wind (w_harsh, an existing file, gain 2.4, in-head like Derelict Estate's crying-woman gust) drags the player step by step to the hole, then "You fall into the dark beneath Salvation" and Beneath Salvation starts when the wind has finished. The old rock-break-on-death scene (bossPull) is removed from the level; the function stays unused.
- Credits for 496706 added on the help page; help text updated.

Dec 13: Opening bell muffled (Dave: too clear)
- The single tower bell toll (c_toll) at the nave entrance now sounds from outside: it goes through the game's wall-muffling (low-pass at 520 Hz and quieter), the same treatment as sounds heard through stone. The gain was raised from 0.5 to 0.85 to keep it audible. Timing and the file are unchanged. New emitter option "occl" for one-shot sounds.

Dec 13: Breaking Wood (Dave's sound)
- "Breaking Wood" by DRAGON-STUDIO (Pixabay 356120), copied unchanged as sounds/hs_woodbreak.mp3 (8.1 s, not clipped). It plays from each pew alcove in the nave (22,17) and (42,15) at steps 20 and 40, at the moment the zombie rises out of the pew, after the loud creak. Gain 1.4. Credited on the help page. The original upload is saved in project files as dragon-studio-breaking-wood-356120.mp3.
- The game has no other breaking-wood events (no crates, barricades or breakable doors).

Dec 13: Nave and altar music (Dave approved sample 4)
- "The Forgotten Nave", composed for this game (General MIDI rendered with FluidR3_GM: steel guitar, cello, soft strings, celesta; D minor, 66 BPM, 2:04). Copied unchanged from samples/nave-music-sample-4.mp3 as sounds/music/h_nave.mp3 and added to sounds/music/bundle2.js. It is the room music for 'Nave and altar room' and loops like the other room tracks; its own fade-out ending gives a short quiet breath before it starts again. The MIDI is in samples/nave-music-sample-4.mid.
- Help page music line updated (and the stale "shambler fight" now reads "Drown Bellman fight").

Dec 13: Balcony music (Dave approved gallery-greek-sample-2)
- "Chorus of the Condemned", composed for this game (General MIDI via FluidR3_GM: soft harp as lyre, low flute with muted strings, low male chorus; E Phrygian, 62 BPM, 1:47). Copied unchanged from samples/gallery-greek-sample-2.mp3 as sounds/music/h_gallerygreek.mp3 (in sounds/music/bundle2.js). It's now the balcony room music and loops. The original Gallery of the Condemned (h_balcony) is kept and still plays on the loading/intro screen.

Dec 13: Sacristy music darker (Dave approved)
- "Among the Vestments" slowed 12% the tape way (pitch about 2 semitones lower), 4 dB cut around 2.5 kHz, low-pass at 3.5 kHz, 3 dB quieter, uncut (55 s). Saved as sounds/music/h_sacristydark.mp3 (in sounds/music/bundle2.js) and now the sacristy room music. The original h_sacristy.mp3 is kept in the files, unused.

Dec 13: Crypt thinned (Dave)
- Removed the ghostly singing run (gw_ghostsing) from the crypt and from the sound list (the file stays in sounds/, unused; its help credit is removed).
- Removed the synthesized "crypt" room hum from the Crypt (ROOMFX). Neither the ossuary nor the crypt has a synthesized bed now.
- Kept: tunnel rain drips, torches, candles, the passing ghost, the tomb ghost, the ear whisper, stone grinds, music.

Dec 13: Crypt rain drips removed (Dave)
- Removed both y_tunnelrain loops from the crypt (tomb hall and near the second heretic). The file stays; Beneath Salvation still uses it.

Dec 13: Crypt ghosts trimmed (Dave)
- Removed the passing overhead ghost (gw_ghost1, steps 322-331) and the sealed-tomb ghost (gw_tombghost, 333) from the crypt and from the sound list. Files kept in sounds/, unused; their help credits removed.

Dec 13 (Dave): Crypt ear whisper removed (gw_earwhisper emitter at step 345, its SAMPLE_NAMES entry and its help credit). The sound file is kept in sounds/.

Dec 13 (Dave): Crypt heretics silenced. New level field muteTypes:['P'] on Haunted Salvation: heretics there make no voice sounds (spot groan hs_groan, taunt, pain, death, prowl) and no fireball launch sound. Fireball impacts and every other sound are unchanged. Heretics in Beneath Salvation and the Bell Tower keep their sounds. No files deleted.

Dec 13 (Dave): Boss swap. The Bishop of Suffering is now the crypt boss: he rises at step 352 (rock break, push back, spirit wind), seals the exit (guardian), 1800 HP, and the suck-in into Beneath Salvation follows his death. His wake line, the HS intro, the Beneath intro and the help page are updated. The Drown Bellman moves to the Bishop's old spot at the end of the Sunken Bells in Beneath Salvation (map (38,8)), 900 HP, stock voice, with a new wake line. Crypt heretics removed from the map (3), so no heretic groans or fireballs in Haunted Salvation; the muteTypes field from earlier today was taken out again. Boss music removed: bossAudio:null means silence during the fight (no synth fallback). h_boss file kept. Tested: rise, fight, death, suck-in and load of Beneath all work; Drown Bellman fight in Beneath works.

Dec 13 (Dave): Bishop of Suffering health lowered from 1800 to 1100 (same on every difficulty).

Dec 13 (Dave): Bishop idle sound. cc_choir (kept in files) replaced by sounds/hs_bishop_idle.mp3: DRAGON-STUDIO Ghost Whisper (351569, same source as his sight sound), the first 5.5 s of the 8.1 s file (Dave asked to cut the noisy start of the reversed sample, which was the near-silent hiss at the end of the original), reversed, lowered about 8 semitones, top cut, low end lifted, stone echo, peak -1.5 dB, echo tail faded (11.7 s). vs idle:['hs_bishop_idle',1.4,10]: at least 10 s of quiet after each play. Added to sounds/bundle.js and SAMPLE_NAMES. Help credit line updated.

Dec 13 (Dave): Bishop rework, nave and balcony fixes.
- Nave: w_ghostwind loop (steps 0-53) removed (file kept). Balcony: w_ghostwhispers gain 0.8 -> 0.4.
- Crypt music: still h_crypt "The Seven Heretics" (verified it plays from the crypt door). The hushed drone sample is not in, pending Dave.
- Bishop behavior: speed 0.8 -> 1.15, leash 3 -> 9, and he now walks to you (crosier kind moves until 1.4 squares away). Melee 12-20 -> 14-22, swing cool 1.4-2.2 -> 1.2-1.9. Strikes: Easy 11-14 s, Normal 7-9 s, Bedlam 5-7 s; creature cap 4/5/6. New slam: 0.9 s after each strike, 8-14 damage if you are within 3 squares. New glide: every 7-11 s when you are 2.5-8 squares away he rushes at 3.2x speed for 1.1 s. HP 1100. Autoplay Normal: finished with 28 hp, no deaths (was ~70 hp before).
- New Bishop sounds (all whole recordings, pitched with asetrate, darkened, short stone echo, peak -1.5 dB; originals kept): hs_bishop_step1-3 (b_step1-3 down 7 st + another step down 12 st), hs_bishop_glide (x_swoosh2 down 6 st + b_breath down 6 st), hs_bishop_idle2 (hs_bishop_idle + hs_groan down 9 st at 1.5 s), hs_bishop_sight2 (hs_bishop_sight + hs_groan down 5 st), hs_bishop_attack2 (x_swoosh1 down 4 st, then hs_bishop_attack), hs_bishop_pain1b/2b (pain + b_breath down 4-5 st), hs_bishop_death2 (hs_groan down 8 st, then the death breath at 0.8 s, hs_bishop_thud down 2 st at 3 s, bones03 down 4 st at 3.6 s), hs_crosier2 (hs_crosier + bones01/02/03 down 3 st at 1.5/3.2/4.8 s). All in sounds/bundle.js and SAMPLE_NAMES. New def fields stepSnd/stepG, glide, slam.

Dec 13 (Dave approved): crypt music is now sounds/music/h_cryptdark.mp3 "Halls of Bone, Hushed" (the crypt-hushed-drone sample, unchanged, 55.8 s, looping), in sounds/music/bundle2.js. h_crypt "The Seven Heretics" is kept, unused.

Dec 13 (Dave): new Bishop sounds approved and kept in, except hs_crosier2 (the strike goes back to hs_crosier, the unchanged Cracking Earthquake). hs_crosier2.mp3 is kept in sounds/ but is out of SAMPLE_NAMES and the bundle. Help line updated.

Dec 13 (Dave): nave north aisle. The hymnal page turns (hs_page1-3) are now constant: every 1.5-3 s while you are within 10 squares of the hymnal (45,13), steps about 78-98. New wind across half the north aisle: w_winter (existing file) loop from the window above the hymnal, steps 74-104, fading in over 74-78 and out over 100-104, gain 0.55 (Dave asked for half a hallway, overriding the two-hallway minimum for this spot).

Dec 13 (Dave approved ideas 1 and 3):
- The congregation stands: the random pew creaks at (30,16) and (50,16) are replaced by once-only creaks that play 2 squares behind you as you reach steps 30, 34, 42, 45, 48 and 50 (alternating sides, rising from gain 0.6 to 0.9; the step-38 creak and pew smash stay). After step 50 nothing creaks until the chancel thunderclap at 53; the altar bench creaks now wait 8-12 s before their first creak.
- The north door opens by itself: new sounds/hs_olddoor.mp3 (Universfield "Old Wooden Door", Pixabay 402153, unchanged, credited) plays at the door when you reach step 65. The two north-aisle shotgunners were taken off the map at (60,13) and (57,13) and now appear awake there at steps 70 and 71 (ambush), so there is a beat of quiet after the door. Added to bundle.js and SAMPLE_NAMES. Help updated.

Dec 13 (Dave approved): crosier cane knock. sounds/hs_crosiertap.mp3 is one knock spliced from freesound_community "Hitting wood against floor" (Pixabay 68272; the 4th knock, 3.88-4.70 s), lowered 4 semitones and layered with a copy an octave down, low end boosted, compressed, short stone echo, peak -1 dB (2.2 s). It plays at the start of every crosier strike (strikeTap, gain 1.6); the Cracking Earthquake follows 0.45 s later (tapLead), and the slam now lands 1.35 s after the knock (0.9 s after the quake starts, as before). In bundle.js and SAMPLE_NAMES; credited on the help page. Original upload saved in project files.

Dec 14 (Dave): Bishop of Suffering made far more formidable (HP still 1100).
- Ward: while any creature he raised is alive he takes only 60% damage (first time, the voice says to kill them first).
- Phase 2 at 50% ("wrath", his sight cry plays again): speed 1.5, range 11, swing 18-28, glides every 4-7 s (faster, longer), slam radius 4 for 10-16, strikes every 5-6.5 s on Normal (8-10 Easy, 3.5-5 Bedlam), up to 6 creatures on Normal.
- Phase 3 at 25% ("last rites", his idle whisper plays): speed 1.8, glides every 3-5 s, strikes raise two pinkies or a zombie and a pinky, and every swing that lands heals him 35.
- New def fields ward/wardSay/phases/drain; engine: hurtEnemy ward, phase switch in the crosier loop, melee drain.
- Autoplay Normal (stands still, ignores his creatures): finished, but would have died 3 times.
Dec 14 (Dave): nave entry gets three more rain windows (rain loops at steps 2, 7 and 12, alternating sides, range 4, gain 0.8). Nave echo lowered: rev 0.5 -> 0.35, echo 0.25 -> 0.12.

Dec 14: Mechanics carried over from Buried Recollections (Dave's HauntedSalvation-mechanics-spec.md, Part 1 in full)
- G (where to go): open directions, low wind and steps to the next turn point or exit, a puzzle lock within 3 squares, progress.
- C (what is around): up to 3 pickups within 8 walking steps, then up to 3 enemies (within 12 walking steps, in sight within 20 squares, or after you within 6 squares even through a wall), nearest first, with "in sight" and "after you". Distances are worked out fresh on every press. An enemy standing between squares takes its nearest open neighbour's distance.
- The old K key is gone. Phone: two-finger swipe up now says G then C.
- L now speaks after turning you: "Already facing the way", "Turned right", "Turned around" or "Turned left", then "Next turn in N steps" or "Exit in N steps". New Options switch "L key speaks after facing the exit" (on). Off gives the old quiet turn. Same for touch and hold and the lost console command.
- V (weapons list): pauses the game; carried weapons, then an enemy-health entry. Up/Down (or W/S) move and wrap, Left/Right repeat, Enter or Space takes the weapon, Escape or V closes. Starts on the weapon in hand. The one-time keyboard reminder plays the first time only. Entries: "Shotgun, in hand. 65 damage. 16 shells. Range: best within 5 steps." The enemy entry lists this level's ordinary enemies weakest first (bosses left out), including ambush enemies and the Bishop's raised dead. No phone gesture yet.
- Kill latch: a low knock (220 to 110 Hz) and a soft tink (1760 Hz plus a quiet 3520 Hz) on every kill, pitch varied 0.95 to 1.05, timed and boosted per weapon as in the spec table. New Options switch "Enemy kill sound" (on). Synthesized UI cue, as the spec gives it.
- R now retreats: 6 squares by itself, away from enemies that are after you or within 8 squares, with the turn sound at each change of heading. Up or Down stops it. Then it names the nearest medkit or health bonus reachable without passing within 2 squares of an enemy ("Medkit behind left, 9 steps, clear of enemies"), or "No medkit you can reach without passing an enemy." R at a puzzle still steps away. Phone two-finger swipe down still turns around.
- Side pickup cues while walking (up to 4 squares to the left or right, nothing in between, once per position): health two bell notes, ammo two clinks, weapon the clinks plus a low 520 Hz tone. Quieter with distance; right first, left 0.35 s later. They follow the existing "Pickup sound indicators" switch (which did nothing on these levels before, since the old pickup wubs are off on bonus levels).
- Slip past (Shift + Left or Right arrow; phone three-finger swipe left or right): needs an enemy 1 or 2 squares straight ahead; moves you through it to the first free square up to 3 beyond, one square every 150 ms, never onto a lock or the exit. No damage during the move and 0.5 s after. 4 s cooldown (a soft 160 Hz click if too soon). "Sidestepping left/right" with a 1 s gust taken at play time from the existing w_cold wind recording (high-passed at 300 Hz, swell 0.35 s, fall 0.55 s, peak-normalized, gain 2.2, 1.5 squares to that side). The w_cold file itself is unchanged. Two footsteps when you land.
- The low-health heartbeat, and on Bedlam the injured breathing, are silent while you are at a puzzle lock.
- Menu "Resume" is now "Continue"; closing the menu or unpausing says "Continuing." Pause says "Press P to continue" on a keyboard.
- Sonar ping removed: F key, three-finger swipe left or right (now slip past), the Sonar ping option and the ping code.
- Spoken help (H and four-finger tap) and the help page updated.

Part 2 (use what fits)
- Already in this game and matching the spec: puzzle skips Easy 2, Normal 1, Bedlam 0; death and win screens ignore keys for 600 ms and say "Press Space or Enter" or "Double tap"; only the double-barrel shoves (within 2.1 squares, 0.15 s freeze, 1.75 s cooldown); the engine supports several checkpoints per level (field ckpts, each with a step and a spoken name) and a Normal-only boss multiplier (normBoss).
- Fixed: solved puzzles from a death before the checkpoint could carry into a later fresh play of the same level after finishing the game; finishing a level now clears them. The help page's skip text was out of date (it said 2 skips everywhere) and now matches.
- Not used here: enemy shuffle (the engine has it as randEnemies, but these levels follow Dave's exact placements and ambushes), the vault dial and candle pentagram puzzles, and crisis text (removed from this game on purpose). Normal boss scaling is not turned on, because the Bishop is 1100 on every difficulty by Dave's choice. No new checkpoints were placed; that's a level-design call for Dave.

Part 3: this game uses the same enemy definitions as Buried Recollections, and its health values already match the spec's list.
Tested in headless Chrome over http: G, C, L, V (open, move, wrap, take, close), slip past (move, cooldown click, no-enemy line), retreat (6 squares, medkit line), side cue from a balcony alcove medkit, menu and pause wording. No script errors.

Dec 14 (Dave): slip past and shotgun knockback
- Slip past is now always exactly 3 squares: through the enemy (1 or 2 squares ahead) to the third square ahead, which must be free and not a wall, lock or the exit (otherwise "No room to get past."). One short footstep (b_step, whole file) plays when you land, to confirm you are past. The gust stays the 1 s piece of w_cold.
- Shotgun: no knockback (unchanged). Double-barrel: knocks the enemy back 1 square and no longer freezes it (the 0.15 s attack delay and the wind-up reset are removed).
- Tested in headless Chrome: enemy 1 and 2 squares ahead, both moves were 3 squares; a double-barrel hit on a Hell Knight pushed it 1 square; no errors.

Dec 14: newer mechanics spec (HauntedSalvation-mechanics-spec (2).md)
- 1.5 Slip past: already matched (cooldown only starts on a successful slip, walking is blocked until just after landing, no damage during the move and 0.5 s after). Dave's own rules stay: always 3 squares, one short footstep on landing.
- Double-barrel shove: now also cancels the enemy's attack wind-up (spec), and it fails if another enemy is standing on the square behind, not only one heading there. It still pushes exactly 1 square with no extra hold, per Dave (the spec says a 0.15 s hold; Dave said 0 freeze). Only the aimed-at enemy, not bosses, bots or an enemy the blast kills; the thud plays. The shotgun still never shoves.
- Part 4, altar pews: the two altar bench creak spots ((58,17) and (64,15), hs_creak1, hs_creak2, cc_creak) are no longer muffled through the stone (new emitter option clear), get a gentle high lift (new option bright: a +4 dB high shelf at 3 kHz) and go from gain 0.55 to 2.6. That puts them about 6 dB over the swinging-cross swooshes, the loudest steady sound at the altar (measured from the files: creaks about -24.5 dB mean, swooshes about -21 dB at gain 0.9). Sound files unchanged.
- Part 4, cold wind: new level field coldWalk. The existing cold wind recording (w_cold, the whole file, looping, unchanged) starts quietly (gain 0.3) on your first step, plays in the centre with no panning, holds until step 38, fades out over steps 38 to 50, and is gone at 50, before the altar pews can first creak (they wake at about step 51 and wait 8 to 12 s). If you walk back toward the door it comes back.
- Tested in headless Chrome: the wind level by step was full at 1 to 38, half at 44, near silent at 49, gone at 50 and 56; no errors.

Dec 14 (Dave): nave ceiling drip
- y_droplets (an existing drip recording, 7.3 s, whole file, unchanged) drips from the ceiling directly above the route at step 6, map (8,16), 2 units overhead. It starts within a second of coming within 3 steps (steps 3 to 9) and repeats every 8 to 11 s while you stay that close, so each play finishes before the next. Gain 2.0 and not muffled, so it sits clearly over the rain windows at steps 2 and 7 (the file is about 7 dB louder than the rain loop before gain). Tested: it played on arrival and again 8 to 11 s later, no errors.

Dec 14 (Dave): broken tile on the left, and a drip fix
- mb_glass (breaking glass, kave msri, already in the game and credited; the closest existing sound to a breaking tile, since there is no tile-break file) plays once, whole and unchanged, at step 15 of the nave, from just to your left against the north wall (map (17,14.9)). Gain 1.8, not muffled.
- Drip fix: the step 6 drip waited an extra 2 to 6 s during the first seconds of a level, so a player walking straight in passed under it before it dripped. It now skips that wait ("now" option) and drips as you arrive.
- Tested twice walking straight in: drip at step 6, glass at step 15, no errors.

Dec 14 (Dave): pigeons at step 15
- "pigeon Sound SFX" (Rahul / MIGHTUSER-, Pixabay 253208), copied unchanged as sounds/hs_pigeon.mp3 (7.0 s, MP3 already, not clipped). It plays once at step 15 of the nave, 0.6 s after the breaking-tile glass, from the same left wall a little ahead, as if the birds startle at the crash. Gain 2.5, since the recording is soft (about -24 dB mean). Added to SAMPLE_NAMES and sounds/bundle.js; credited on the help page. The original upload is saved in project files as mightuser-1-the-pigeon-sound-sfx-253208.mp3.
- Tested over http and file://: drip at 6, glass then pigeons at 15, no errors.

Dec 14 (Dave approved): a 1750s church
- New areas: Altar (steps 53 to 66, from the chancel step to the north door) and North aisle (67 on, back down to the gallery stair). Both keep the nave music (h_nave) without restarting. They are spoken on entry. The door-creak at area changes is already covered there by the thunderclap and the north door.
- Echo: nave and north aisle reverb 0.35 to 0.25, echo 0.12 to 0.06 (wood and plaster). Altar reverb 0.16, echo 0.02, with carpet footsteps (ag_walkcarpet). Ossuary 0.55/0.35 to 0.4/0.22 and crypt 0.6/0.42 to 0.3/0.15 (brick), each with the outside rain faint and muffled (rain 0.04 and 0.05, low-passed at 350 Hz). Balcony and sacristy unchanged.
- Entrance: the tower clock (clock, existing recording, looping from its start) ticks overhead from the start, full through step 4, fading out by step 6. New loop option "now" lets it start at once instead of waiting the usual first seconds.
- Sacristy: a fireplace in the south wall at step 231, map (76,19.9): castle_fire loop (gain 0.9) and a ticking mantel clock p_clock loop beside it (gain 0.5), both heard within 4 steps.
- Crypt: iron vault gates rattle once each as you pass: tomb hall at step 312 (north wall, (118,21.1)) and at step 332 (east wall, (127.9,29)), a random one of hs_chain1 to hs_chain3, gain 1.1.
- The storm stays. No new files, nothing synthesized.
- Tested with autoplay weapons in headless Chrome: clock at the entrance, Altar and North aisle announced with carpet steps from 54 to 67, echo values switched as listed, fire and mantel clock in the sacristy, both gate rattles in the crypt, no errors.

Dec 14 (Dave): Ossuary removed; the sacristy now leads straight to the crypt
- Map: the ossuary's bone hall, its stair up, upper passage, alcoves and the walk to the crypt door are filled in. The top six cells of the old ossuary stair stay as the crypt stair (steps 240 to 245, stone stairs down), then one step east to the crypt door at step 246. The whole crypt (its rooms, tombs, enemies, pickups, the exit and the hole) was moved 36 squares west to meet it, unchanged in shape. Level is now 317 steps (was 367).
- Kept and moved: the reliquary lock now seals the crypt door at (72,28), step 246 (the level's only puzzle). The double-barrel shotgun (the old ossuary's) now lies at the top of the crypt stair, (71,23), so the Bishop fight is as before.
- Removed with the ossuary: hell knight, two lost souls, the three alcove ambushes (imps at 258 and 287, lost soul at 264), shells and medkit, the w_cold wind run, both bone-hall whispers (gw_bonewhispers), "I see you" (hs_iseeyou), bones01, bones02, the breath, b_water, chains, p_woosh, fd_stone and the stairs there. The sound files are all kept. The two help credits for gw_bonewhispers and hs_iseeyou are removed, since those sounds no longer play.
- Shifted to match: Crypt area now starts at 240 (Ossuary area gone; its music h_ossuary no longer plays), checkpoint "the crypt door" 297 to 247, Bishop rise 352 to 302 at (83,24), suck-in 357 to 307, crypt emitter positions moved with the crypt, rain/weather progress points rescaled to the new length. The crypt route is checked identical in shape.
- Tested with autoplay weapons from step 232: grenade launcher, Crypt announced at 240, double-barrel, lock opens, Bishop rises at 302 and dies, wind drags you in, Beneath Salvation loads. No errors.

Dec 14 (Dave): churchyard passage between the sacristy and the crypt
- Map: the sacristy's side door is at (70,21), right after the grenade launcher (step 238). The churchyard runs west along row 21 to the iron gate at (38,22), then back east along row 23 to the crypt's outside door at (71,23), where the double-barrel lies at the top of the crypt stair. (71,22) is filled in. Two turns, 67 steps (239 to 305). Level now 383 steps.
- New area "Churchyard" at step 239: grass floor, reverb 0.08, rain 0.75 with the lowpass opened to 7000 Hz (the Long Rest graveyard's values), no room bed (the old outside bed has a synthesized noise layer), and no music (roomAudio Churchyard:null).
- Sounds, all whole and unchanged: castle_door as the side door bangs open, followed 1.3 s later by a gr_strike thunder crack; w_harshloop wind overhead the whole way (full from 239 to 300, fading out by 306); g_thunder every 12 to 20 s and gr_thunder every 16 to 26 s, clear, only in the churchyard; cc_crow from two graves (61,19.6) and (46,24.4); g_gate once at the gate; s_stone as the crypt's outside door grinds open.
- From the Long Rest set-aside zip: g_gate and g_step1 to g_step5 (CC0) copied unchanged into sounds/, added to SAMPLE_NAMES and sounds/bundle.js, and the grass footstep branch put back. Credited on the help page.
- Fix: swinging crosses (pend) were heard through the wall from the churchyard, 5 rows below the nave. They now also need a walking path of 11 squares or less (cells in walls keep the old distance rule, so the Bell Tower censers and bells are unchanged).
- Shifted by 66: Crypt area 240 to 306, lock (72,28) at step 312, checkpoint 247 to 313, Bishop rise 302 to 368, suck-in 307 to 373. Weather keeps its step points; the churchyard is full storm (1).
- Tested with autoplay weapons from step 230 and 300: side door and thunder, Churchyard announced, grass steps 239 to 305, gate at 271, crows, thunder, stone door at 305, Crypt at 306, lock, Bishop rose and died, Beneath Salvation loaded. No crosses or nave sounds in the churchyard. No errors.

Dec 14 (Dave approved): churchyard enemies, music and the Mausoleum
- Music: Nocturne for the Buried (m_graveyard, from the Long Rest set-aside zip, unchanged) plays in the churchyard only (roomAudio Churchyard). Silent in the Mausoleum (Mausoleum:null). File in sounds/music/; for file:// it is in a new sounds/music/bundle3.js (EC_MUSIC_BUNDLE3, where the engine looks for m_ music). MUSIC_TITLES entry added.
- Enemies (ambush = appears awake at that step): zombies at (52,21) and (49,21) at step 250; imp at (38,23) at step 266, beyond the gate; imp in the map at (42,23), step 277; two hellhounds (D) at (62,23) and (64,23) at step 292, right after the Mausoleum. Pickups: shells (8) at (40,23), step 275; medkit at (69,23), step 304.
- Mausoleum: on the return path, steps 280 to 289. Tomb door with the knock puzzle at (45,23), step 280, marked fixed so it is always the knock puzzle. Area Mausoleum at 281, Churchyard again at 290. ROOMFX Mausoleum: stone, reverb 0.45, echo 0.25, rain 0.08 muffled to 500 Hz, no bed. Chains (hs_chain1 to 3, random, every 10 to 18 s, in the Mausoleum only), s_stone at the back door (55,23). The churchyard wind keeps playing continuously but drops to a quarter inside (new loop option dim:[from,to,gain]). Thunder and crows are churchyard-only.
- Fix: the crypt's reliquary lock was being swapped for a random puzzle on each play (the bonus-level puzzle deal). It is now marked fixed, so it stays the reliquary lock as the help page says.
- No change to the map shape or step numbers (still 383 steps). Tested with autoplay weapons from step 236: music in the churchyard, zombies, imps, gate, knock lock solved at 280, Mausoleum silent with chains, hellhounds at 292, crypt lock, Bishop, Beneath Salvation loaded. No errors.

Dec 14 (Dave approved): a longer church, 383 to 547 steps
- Tower foot (new, steps 0 to 35): you now start at (24,2) and walk west along row 2, then south down col 2 to the west door at (2,16). The tower clock (moved here) ticks overhead from 0, full to 30, gone by 38. Bell ropes creak in the draft (x_rope1 to 3, random, every 5 to 9 s, at (14,1.3) and (1.3,8), tower foot only). The west door slam and single toll now happen as you step from the tower foot into the nave. The cold wind (coldWalk) now runs from the first step of the tower foot to 74, fading out by 86. Music h_nave from the start. ROOMFX Tower foot: stone, reverb 0.3, echo 0.1, rain 0.15 at 900 Hz.
- Nave and altar room 36, Altar 89, North aisle 103, Balcony 164 (everything there shifted by 36, nothing else changed).
- Singers' loft (Dave chose this instead of a U, which can't be walked without doubling back): the balcony now runs on past the old back stair along row 7 to x 118 (steps 248 to 281). A choir echo (y_choirecho) rises once as you enter; loft creaks (hs_creak1 and 2, random). Same music and acoustics as the balcony. The old back stair (col 84) is filled in; a new narrow stair runs down col 118 (rows 8 to 18, "stairs down to the next floor" at 8 to 12), then a passage west along row 19 into the sacristy's east end. The back-stair zombie is now at (112,19), at the foot of the new stair.
- Sacristy area from 287 (middle of the new stair); the sacristy room itself from 327 (fireplace, pinkies, grenade launcher as before).
- Vestry records passage (new, steps 343 to 405): from the grenade launcher it runs west along row 21 (the churchyard's old outbound row, now indoors) to x 8, ending at the churchyard door (8,22). Pages turn by themselves (hs_page1 to 3, two spots), mice (hs_mice), a guttering candle loop (gw_candle at (30,20.3)); the sacristy's mantel clock fades behind you. Sacristy music carries on. ROOMFX Vestry: wood, reverb 0.14, rain 0.05 at 500 Hz.
- Churchyard (406 to 469) is now one straight run east along row 23 from the vestry door to the crypt's outside door; the turn at the gate is gone and the gate (g_gate) creaks as you pass through it at (38,23), step 436. The side-door bang and thunder crack (castle_door + gr_strike) now play at the vestry door. Zombies at (20,23) and (23,23) appear at 411, imp at (38,23) at 432, Mausoleum 445 to 453 (knock lock at 444), hellhounds at 456, medkit at 468. Thunder and crow emitters moved onto the new row. Wind from 406, fading to the crypt door at 470, dimmed in the Mausoleum.
- Crypt 470 (stair top), reliquary lock 476, checkpoint 477, Bishop rises at 532, suck-in at 537.
- Tested with autoplay weapons from the first step to Beneath Salvation in one run: all areas announced in order, music switching as listed, tower ropes, choir echo, vestry pages and mice, both locks, Bishop killed. No errors.

Dec 14 (Dave): recorded footsteps everywhere in Haunted Salvation
- 'Haunted Salvation' added to RECWOOD, so stone floors use ft_stone and wood floors use ft_wf (the recorded footsteps Derelict Estate and Beneath Salvation use), and the faint wall echo of your step is a quiet copy of the recording. Carpet (ag_walkcarpet), grass (g_step1 to 5) and the wooden stairs (woodstair1) were already recorded. Guidance cues unchanged.
- Tested with autoplay weapons from the tower foot to Beneath Salvation: only recorded footsteps played, no errors.

Dec 14 (Dave): church bell at the tower foot, not a clock
- The ticking clock loop at the tower foot is removed (Dave: wrong sound; clock.mp3 is kept, nothing deleted). In its place the church bell (x_churchbell, freesound_community, Pixabay 5993, the Bell Tower's bell; whole file, unchanged) rings once overhead as the level starts, 0.8 s in, from above the middle of the tower passage (13,1), gain 1.4. The bell ropes still creak. The single toll after the west door slams (c_toll, nave step 45) is unchanged.
- Tested: bell at step 0, ropes, door slam at 36, toll at 45, no errors.
- Then (Dave): the bell rings the whole way down the tower foot. x_churchbell is now a loop overhead, from its start, full from step 0 to 33 and faded out by 38 (just inside the west door). Tested: bell full from 0 to 33, gone by 38, then door slam at 36 and toll at 45. No errors.

Dec 14 (Dave approved): the nave congregation fight
- Tower foot, step 28 to 31: shells (2,7) and (2,8), the double-barrel (2,9), medkit (2,10), on the route just before the west door. The crypt stair's double-barrel (71,23) is now a box of shells.
- Hymn: y_choirverb (53 s choir recording already in the game) loops from the pews at (38,16), faint and muffled through the door from step 30, full from 36, and stops dead after step 55. It never restarts if you back up (new loop option latch). PLACEHOLDER: Dave will send a new choir chant; to swap it, put the new file in sounds/ and change the emitter name y_choirverb on the Haunted Salvation level line. cc_choir was the first pick but it is only 1.6 s long, too short to loop.
- New level field congregation {at:56, seal:89, easy:12, seats, gap, thunder, creaks, done}. At step 56 (x 22): 1 s of silence, then one thunderclap at you (random of sm_thunder, g_thunder, gr_thunder, gr_strike; this replaces the old chancel-step thunderclap), then from 3 s a pew creak (hs_creak1, hs_creak2, cc_creak) beside each seat, nearest first, every 0.8 to 1.3 s, and 0.35 s after each creak a zombie stands up in the aisle there, awake (sight voice). Seats are aisle cells x 28 to 47; Easy uses the first 12, Normal and Bedlam all 20. The fight's clock pauses with the game.
- While they stand: the wrong-way buzz is off, and walking onto step 89 (the chancel step) or beyond is blocked: "The congregation still stands. Put them down first." When the last one dies: the tower bell tolls (c_toll) and "The congregation is still. The way to the altar is open."
- Removed for this: the old chancel thunderclap (55,16), the row-by-row rising creaks behind you (8 enter emitters, x 20 to 52), and the two pew-smashing ambushes with their woodbreak sounds ((22,17) and (42,15)). The random pew creak near the door (14,16) stays. Level length unchanged (547).
- Tested on Normal with autoplay weapons in god mode: hymn, silence, thunder at 58, 20 creaks and 20 zombies rising, seal held, toll and message after the 20th kill, then on to the altar and north aisle. The autoplayer stood in the aisle instead of retreating and took 99 damage, so it is a real fight. No errors.
- Dec 14 (Dave): the congregation's chant is now Dave's pick, freesound_community "short synth vocal dark chant mystery fantasy loop" (Pixabay 96334), copied unchanged as sounds/hs_hymn.mp3 (5.9 s loop, whole file, in sounds/bundle.js; original also in project files as freesound_community-dark-chant-96334.mp3). It loops from the pews at (38,16), rising steadily from silence at step 29 to full at 55 as you walk toward them, and cuts off within a fraction of a second at step 56 (the scene trigger), then never restarts. y_choirverb is no longer used here (file kept). Credited on the help page. Tested: level rose 0.17 to 1.00 between steps 33 and 55, silent at 56. No errors.

Dec 14: test build 6 (test-builds/haunted-salvation-test-6.zip) made at Dave's request. "Last updated" line set to the build time, and the Haunted Salvation intro's route sentence updated (bell tower, singers' loft, vestry, churchyard, reliquary lock; the ossuary and the changing puzzle were out of date).

Dec 14 (Dave, from test 6): chant inaudible, no rain in the churchyard
- Chant: it was playing, but from a fixed spot in the middle of the pews (38,16), 36 squares from the west door, so the distance made it nearly silent until late. It now sounds from the pews 6 squares ahead of you all the way up the aisle (loop option ahead:6, ref 8, so it is at full strength at that distance), gain 2.0, rising from half volume as you step in the door (heard muffled through the door from the tower foot, step 30) to full at 55, then cut at 56 as before.
- Churchyard rain: the room rain (rain.mp3, rain 0.75 open to 7000 Hz) was running at full gain in the test, but under the wind, thunder and music it was too faint. Added the same rain recording (rain.mp3, whole file, unchanged, starting 20 s in so it doesn't double the room rain) as a loop overhead the whole churchyard (406 to 469, gain 1.3), dropping to 15% inside the Mausoleum and fading out at the crypt door. No rain or thunder files removed.
- Tested: chant at 1.2 at the door rising to 1.9 at 54, off at 56; churchyard rain on at 412 and 460, low in the Mausoleum (448), off in the crypt. No errors. Test build 7 made.

Dec 14 (Dave, from test 7): outdoor start, straight entrance, chant fixes (test 8)
- The tower foot is now outdoors: you start at the churchyard gate (g_gate opens behind you) and walk one straight grass path east along row 16 to the west door, with no turns. The map was shifted 35 columns east to make room; all step numbers are unchanged (nave still starts at 36). Shells, double-barrel and medkit are on this path at steps 28 to 31. The bell ropes were removed (indoor sound).
- Rain: rain.mp3 loops overhead the whole approach (steps 0 to 35, gain 1.3) on top of the room rain (open to 7000 Hz), fading out as you go through the door.
- Thunder outside: distant rolls only, no thunderclap. g_thunder every 9 to 15 s and gr_thunder every 12 to 18 s, placed far off in the sky, plus crows (cc_crow) in the trees. All existing recordings; nothing synthesized. The church bell (x_churchbell) keeps ringing overhead the whole way to the door.
- Chant swell, done the same way as Derelict Estate's guest wing hallway (a gain ramp over the steps, sound kept a fixed distance ahead of you): it is barely there outside at step 30, soft at the door (36), and rises steadily to full at 55, then cuts at 56 as before. Tested level: 0.92 at step 42, 1.42 at 49, 1.90 at 55, off at 56.
- Chant clipped at the end: the recording itself ends mid-note (it stops at full level in the last 20 ms, and starts with 0.1 s of silence), so plain looping gave a hard cut and a small gap each pass. The file is unchanged. The game now plays whole copies back to back, each one overlapping the last by 0.45 s (new loop option xloop [head, overlap], playXLoop), so the cut is covered by the next pass and there is no gap. Only the 0.1 s of leading silence is skipped.
- Intro route sentence and help page updated for the outdoor start and the chant.
- Tested on Normal with autoplay weapons in god mode: rain, bell, gate, crows and thunder outside, chant rising and cutting, congregation 20 of 20, no errors.

Dec 14 (Dave): Sanctus hymn, storm scene, music gate, floors, weapons (test 9)
- Hymn: Dave's "Catholic Church Hymn Sanctus in Cathedral" (Michael Mroziak / DOBCommunications, Pixabay 248264), copied unchanged as sounds/hs_sanctus.mp3 (50 s, added to sounds/bundle.js; original also kept as dobcommunications-sanctus-248264-original.mp3). Same emitter as before (pews 6 squares ahead, ramp 0.06 to 1 over steps 30-55, cut at 56), gain 4.4 since the recording is about 7 dB quieter than the old chant. It loops whole, each pass overlapping the last by 1 s under its natural fade (xloop [0,1]). hs_hymn (96334) is no longer used; file kept, credit removed from the help page.
- Scene at step 56 ("back in time", then the dead): hymn cut, 0.5 s later one thunderclap (sm_thunder or gr_strike only, no distant rolls) placed 4 route squares ahead and 3 up, above the nave rather than on top of you (congregation thunderAhead/thunderH/thunderT); 0.8 s: wind_gust (existing 3.8 s recording, whole) very loud (3.5) centred on you (storm/stormG/stormT); from 3.2 s, as the gust dies away, the pews creak and the zombies stand, every 0.6-1.0 s (riseT, gap).
- Music: the nave track (h_nave) no longer plays in the Tower foot or the Nave and altar room until every congregation zombie is dead (congregation.musicAfter). Before that those areas are silent.
- Floors: North aisle is carpet (ag_walkcarpet), continuing from the altar to the gallery stair; the stair steps are the wooden stair recording (woodstair1, unchanged); the Balcony floor is now stone (ft_stone). Singers' loft stays wood.
- Step 15: the wine-glass sound (mb_glass) is removed; the pigeons (hs_pigeon) now play centred on you (atPlayer) instead of from the left.
- Weapons: tower foot bench (31,16) is now a grenade launcher with only 3 grenades (new item letter U); its two shell boxes and the double-barrel are gone, medkit kept. The sacristy's grenade launcher (106,21) is now the double-barrel. The nailgun (68,13, north aisle, step 136) and the balcony nails (83,7, step 211) are removed.
- Tested on Normal with autoplay weapons in god mode: launcher picked up, hymn rising 1.1 to 3.9 by step 52 and off at 56, thunder at 56, wind at 57, 20 zombies, music silent until the last one fell, then h_nave; carpet through the north aisle, stone on the balcony. No errors.

Dec 14 (Dave): test 10, the congregation reworked
- New enemy "Risen worshipper" (EN.Z, never on the map; spawned only by the congregation scene): melee only, no gun, 60 health, slow (speed 1.1), claws for 6 to 12 every 1.2 to 1.8 s. Recorded zombie voices, pitched lower (FDMAP Z, rate 0.8). Congregation field type:"Z". The V key's enemy-health entry lists it while the congregation stands. The old Zombie (20 health, rifle) is unchanged elsewhere.
- Cold wind (coldWalk, w_cold) now full to step 31 and gone by 36 (the west door), not 74/86. No wind under the hymn or the fight.
- Random house thunder for this level is g_thunder and gr_thunder only; gr_strike (the crack) taken out of that pool, so no crack can land at the tower foot or in the nave. The scene's own thunderclap and the vestry-door crack are unchanged.
- Storm wind at step 56: "magic (5)" by Yodguard (Pixabay 378630), copied unchanged as sounds/hs_magicwind.mp3 (8.0 s; one loud rush of about 1 s, then near silence). Replaces wind_gust (file kept). Gain 2.5, which matches the old gust's peak at 3.5. The pews now start creaking at 2.2 s (was 3.2), as the shorter rush dies.
- After the last worshipper falls: the toll and the spoken line as before, then about 5 s of silence after the toll, then "Crow Caw with Echoing Reverb" by DRAGON-STUDIO (Pixabay 472375), copied unchanged as sounds/hs_altarcrow.mp3 (5.0 s), from high in the altar's southeast ceiling corner (101.6,16.6, height 3) at 6.8 s, gain 0.8. It uses its own panner (ref 10, rolloff 1) so it carries across the church to the doorway. The nave music now starts at 10 s (field after: crowAt, musicAt), not at the last kill.
- Both new sounds in SAMPLE_NAMES and sounds/bundle.js, credited on the help page. Help text: no more "ghostly wind down the center aisle" (it was removed earlier), "narrow tower foot" now "the path outside", the dead claw and carry no weapons, the wind rush and the crow described.
- The duplicate Sanctus at the top of the build (dobcommunications-sanctus-248264-original.mp3) is left out; its audio is identical to sounds/hs_sanctus.mp3.
- Tested in headless Chrome, Normal, autoplay weapons, standing in the aisle: 20 Risen worshippers rose and clawed, player 100 to 33 health, no gunfire; cold wind gone at 36; thunder, wind 0.3 s later; toll at the last kill, crow 6.8 s later, music 10 s later. No script errors. (The only failed request is the Google web font, which is offline anyway.)

Dec 14 (Dave): test 11, harsh wind replaces the thunderclap and the rush
- At step 56 the scene's thunderclap is gone (congregation thunder:[]) and the Yodguard rush is replaced by "Harsh Wind" by DRAGON-STUDIO (Pixabay 515272), copied unchanged as sounds/hs_harshwind.mp3 (13.4 s, stereo). It starts 0.5 s after the hymn cuts, where the thunder was. It plays in the head, not from a point (new congregation option stormHead), so the recording's own left-right swirl (up to about 8 dB each way) is kept. Gain 1.2, matching the old gust's loudness. Its loud part runs from about 2 to 7 s, so the pews now start creaking 8 s into the scene (riseT 8.0), as it dies away.
- hs_magicwind (Yodguard, 378630) is out of SAMPLE_NAMES, the bundle and the help credits; the file stays in sounds/. Harsh Wind is credited on the help page and the scene text updated.
- Fix (also in test 10): the nave music hold covered only the Tower foot and the nave, so walking up to the altar right after the last kill started the music before the silence and the crow. musicAfter now also covers Altar and North aisle.
- Tested in headless Chrome, Normal, autoplay weapons: no thunder, wind at the scene start, creaks from 7.5 s after it, toll at the last kill, crow 6.8 s later, music 10 s after the kill even with the player at the altar. No script errors.
- Waiting on Dave's "Crowd in panic" (freesound_community, Pixabay 66480) for a more cinematic transition.

Dec 14 (Dave, working copy, no test build yet): panic, darker wind, freeze
- New sound sounds/hs_crowdpanic.mp3, made from freesound_community "029586_Crowd in panic" (Pixabay 66480), first take only (0 to 11.6 s): driven into a soft clip with a low growl layer, slowed like a tape winding down (speed 1.0 easing to 0.38), echoes every 0.43 s alternating sides and darkening, into a large stone reverb (24.7 s, peak -1.5 dB). Dave approved sample 1. Plays in the head at the hymn cut (congregation crowd/crowdG/crowdT), gain 1. Credited on the help page.
- Harsh Wind is now an undertone: gain 0.5 and a 2400 Hz lowpass (new option stormLp), as in Dave's approved preview 2.
- Freeze: for 3.5 s from the hymn cut the player can't move (scene lock, congregation freeze). Optional spoken line during it (congregation say/sayT), empty until Dave picks one. Fix needed for this: the scene clock now keeps running while the scene lock is on.
- Tested in a debug copy holding the up arrow: locked at step 56 from 5.27 s to 8.83 s, crowd at once, wind 0.5 s later, creaks from 8 s. No script errors.
- Dave picked the freeze line: "They were still singing when the heretics came up through the floor." (congregation say, spoken 0.3 s after the hymn cut). Help page updated.
- Freeze line changed by Dave to: "277 years have passed since these walls have seen comfort, light, and life."
- Haunted Salvation intro replaced by Dave's text: "Inspired by the original Quake 3 Arena level Haunted Salvation. Converted from the original map and enhanced into an audio-only experience created by David Law." The old intro (Exeter, 1978, heretics, route walkthrough) is gone.
- Tower foot footsteps (only there): "Walking in long dry grass" by freesound_community (Pixabay 67644), copied unchanged as sounds/hs_drygrass.mp3 (30.1 s, mono). REC_STEPS.drygrass uses 16 clean single steps cut at play time (0.5 s each), gain 11 because the recording is about 20 dB quieter than g_step; roomFx Tower foot rec:"drygrass". The Churchyard keeps the g_step grass set. Credited on the help page.
- No wall echoes outdoors: new roomFx flag noEcho on Tower foot and Churchyard (both visits); the step-by-wall echo (SND.echo) is skipped there. Alcove and other wall cues unchanged.
- Harsh Wind out of the scene (storm null; out of SAMPLE_NAMES, bundle and credits; file kept in sounds/). New lead-in: "Warp! - version 1" by Shiden Beats Music (Pixabay 21795), copied unchanged as sounds/hs_warp.mp3 (31.8 s). It starts at step 51, five steps before the scene, from 25.8 s into the file (its last swell; at a held-key walking pace of 0.31 s a step the peak lands on the hymn cut at step 56, and it is gone about 4.5 s after the cut), in the head, gain 1.4, once per life (congregation pre). Credited on the help page; scene text updated.

Dec 15 (Dave): test 12 = all of the working-copy changes above (panic crowd, freeze and spoken line, new intro, dry grass steps on the Tower foot, no wall echoes outdoors, warp lead-in). Tested in headless Chrome before packing.

Dec 15 (Dave), working copy after test 12:
- Tower foot dry grass steps much quieter: gain 11 to 2.8 (about 12 dB down). Dave: too loud and distracting.
- Warp plays whole at normal speed from its start (no offset) at step 51, gain 1.4. It runs 31.8 s, so its big swell (about 25 to 29 s in) lands in the fight.
- Crow: no more time-after-kill trigger (crowAt removed). It plays 3 s after the nave music (h_nave) actually starts (after.afterMusic). If music is off and the track never starts, it counts from 6 s after the music would have started.
- Risen worshipper footsteps: five new sounds hs_wstep1 to hs_wstep5, made from Dave's own bones01, bones02 and bones03 (no new credit needed). Each: a bone clatter cut from one file and slowed (rate 0.70 to 0.82, lower and heavier), a softer rattle from another cut dragging 0.07 to 0.12 s behind (lowpassed 3 kHz), and a very slow low copy of the clatter as a stone thud; 0.68 s each, peak -3 dB. A sixth version was dropped at Dave's request (jumpy with the others). EN.Z stepSnd (random pick each step, at the worshipper's position), stepG 0.6.
- Freeze line now counts from 1750 to the current year when it plays: "{years} years have passed since these walls have seen comfort, light, and life." (congregation sayFrom 1750; 276 in 2026). The help page shows the same count, worked out when the page opens.
- The first-time alcove tip no longer fires during the freeze or on the scene step (an alcove at step 56 made it talk over the years line, and with a screen reader it replaced the line). It waits for the next alcove.

Dec 15 (Dave): test 13 = test 12 plus the working-copy changes after it (quieter grass steps, whole warp, crow 3 s after the music, bone footsteps for the worshippers, years counted from 1750, alcove tip held near the scene). Tested in headless Chrome before packing.

Dec 15 (Dave), working copy after test 13:
- Worshipper bone steps were inaudible in play: stepG 0.6 to 1.8 (about 9.5 dB louder).
- Warp: holds full level to its halfway point (15.9 s), then fades slowly (linear) to silence at its end (pre.fadeHalf).
- The alcove beside the scene step: no chime, no pause and no tip within 2 steps of the scene while the congregation stands. After they are dead it chimes as normal.
- Droplets (y_droplets) moved from inside the west door (43,16) to the far end of the North aisle by the Balcony stair (42,13, heard at 41.6,13.6, steps about 159 to 164), and only in the North aisle area, so they come after the scene.
- Crow now 6 s after the nave music starts (was 3).

Dec 15 (Dave): test 14 = test 13 plus louder bone steps, warp fade from its halfway point, silent alcove by the scene, droplets moved to the Balcony stair, crow 6 s after the music. Tested in headless Chrome before packing.
- Tower (west) door: hs_olddoor (Universfield, "Old Wooden Door", Pixabay 402153) split into its opening (0.03 to 1.58 s) and closing (1.60 to 3.0 s), each slowed to 0.8 (deeper, longer), more low end (+ lowpassed 180 Hz layer), a deep thud copy under the closing impact, and a stone-church reverb tail: sounds/hs_towerdoor_open.mp3 (4.3 s) plays on entering step 34, one step before the door; sounds/hs_towerdoor_close.mp3 (4.4 s) plays 1.8 s after entering step 36 (replaces castle_door there). castle_door now plays at the north door (where hs_olddoor was). hs_olddoor out of SAMPLE_NAMES and the bundle; file kept. Help credit and text updated.
- Tower door redone at Dave's request (the reverb made it not sound like a door): no reverb at all (the game adds its own room echo), slowed to 0.88 instead of 0.8, same extra low end, closing thud a little lighter. Open 1.5 s, close 1.7 s.
- Years line moved from the freeze to entering the nave: spoken and shown once per life 0.3 s after entering step 36, queued right after the area name (congregation sayAt 36, sayDelay 0.3); at 2.4 s it ran into the warp at a held-key walk. The freeze has no spoken line now.

Dec 15 (Dave): test 15 = test 14 plus the new tower door (split hs_olddoor, dry and heavier), castle_door at the north door, and the years line on entering the nave. Tested in headless Chrome before packing.

Dec 15 (Dave), working copy after test 15:
- Warp fade fixed: the linear fade from the halfway point was not audible (its own swell at 25 to 29 s is about 9 dB louder and cancelled it). Now an even-in-dB fade from 15 s to the end (pre.fadeAt 15): about -34 dB at 16 s, -48 at 20 s, near silent by 24 s.
- Risen worshippers no longer voice sight, attack, pain, taunt or close (new def field mute, checked first in evoice). They still have their death sound, the bone steps, and the claw hit when one strikes you.
- Worshipper death: "Bones Cracking" by DRAGON-STUDIO (Pixabay 482875) cut into 7 versions (hs_wdie1 to 7: four crack clusters, the whole crack, two slowed to 0.88), each lowpassed at 2.2 kHz (muffled) and set to -8 dB peak. EN.Z vs.death picks one at random. Credited.
- Tower foot: Harsh Wind (hs_harshwind, back in SAMPLE_NAMES and the bundle) loops along the path, straight to the ears so its stereo swirl is kept (new loop option head), crossfaded 4 s between copies, gain 1.4 (about 2 dB over the church bell), full from the gate to step 34 and gone by 37 at the west door. Credited; help text mentions it.

Dec 15 (Dave): test 16 = test 15 plus the warp fade from 15 s, worshipper voices muted (sight, attack, pain, taunt, close), bone-crack deaths, and the swirling wind on the tower foot path. Tested in headless Chrome before packing.

Dec 15 (Dave), working copy after test 16:
- The Sanctus no longer cuts dead at step 56. It winds down under the panic: the playing copies slow from 1.0 to 0.45 (pitch and speed drop together), a lowpass sweeps 18 kHz to 500 Hz, and it fades out evenly in dB, all over 5 s (emitter windDown [5,0.45,500]; new windDown() on playXLoop, which now has a lowpass stage).
- Fixes needed for the wind-down: the hymn loop was also stopped for leaving its step span (56 is past 55) and by the latch; both now wait until the wind-down ends. The fade is -60 dB relative over 5 s (about 12 dB a second).

Dec 15 (Dave): test 18 = test 16 plus the hymn winding down into the panic. Tested in headless Chrome before packing.

Dec 15 (Dave), working copy after test 18:
- Worshipper death cracks were not audible in play (at 4 to 10 squares they landed around -20 to -28 dB under gunfire). Rebuilt the 7 versions at -3 dB peak (was -8) with the lowpass at 3.2 kHz (was 2.2, still muffled, a bit more crack edge), and vs.death gain 2.5 (was 1). About 13 dB louder overall.
- Pigeons (hs_pigeon) moved from the nave (step 52) to the first step of the Balcony stairs (41,12, step 164), still centered on the player, once.

Working copy change (no zip): Choir loft (Bell Tower level) now plays the music bed sounds/music/h_ghostloft.mp3 (Ghost Atmosphere, alesiadavina, Pixabay) instead of silence. Church bell in the loft muffled further (170-280 Hz); rain in the loft low-passed to 260 Hz. Help page credit added.

Working copy change (no zip): the muffled bell, muffled rain (260 Hz) and ghost bed (h_ghostloft) now belong to Haunted Salvation's Singers' loft; the Bell Tower level's Choir loft is back to its original settings.

Working copy change (no zip): Sacristy now plays the new harpsichord suspense piece (h_sacsuspense); the old Sacristy track is copied to the Mausoleum as h_mausoleum ("The Quiet Dead"); the Vestry keeps the old track.

Working copy change (no zip): Churchyard now has the same conditions as the Tower foot (dry grass footsteps, no wall echo, same reverb and rain), without the wind.

Working copy change (no zip): Mausoleum music removed (silent); h_mausoleum copy deleted.

=== Dec 15: changes from the other Haunted Salvation working line (made after test 9), grafted onto this build ===

Dec 15 (Dave): loft music, music fallback, mausoleum, crypt, Bishop, grenades (no test zip yet)
- Singers' loft music is now Dave's attached "Ghost Atmosphere: Ghostly Singing" (AlesiaDavina, Pixabay 188635). It is the same audio as sounds/gw_ghostsing.mp3 (decoded audio identical), so roomAudio "Singers' loft":"gw_ghostsing" plays that file, unchanged and looping. Title "Ghostly Singing".
- Sacristy "old default MIDI": in tests the sacristy and vestry play h_sacristydark ("Among the Vestments", the darker version Dave approved Dec 13). The old synthesized tracks only play if a room's recording hasn't loaded. Now any room listed in roomAudio stays silent instead and retries loading its track every 15 s; the synthesized music can no longer play in Haunted Salvation rooms.
- Bug fix: if you start past the congregation seal (step 89), e.g. after dying and restarting at the crypt checkpoint, the congregation used to wake in the nave and the seal froze you in place. Now it counts as already done.
- Congregation: the spoken "The congregation is still. The way to the altar is open." is removed (Dave, for now). The toll stays. The seal message ("still stands") stays.
- Mausoleum mini-boss: stepping in (step 446) grinds a tomb lid open (s_stone at (88,23.6)); a Hell Knight (400 HP) rises at (89,23) with two zombies at (86,23) and (87,23), and an imp at (91,23) (ambush steps 446-448).
- Crypt tension: the Bishop's crosier knock (hs_crosiertap) sounds from his tomb (118,24) every 13-20 s anywhere in the crypt, clear, getting louder as you get closer; bones settle (bones01-03) at steps 480 and 500; tomb ambushes: 2 zombies at 486, 2 imps at 498, a pinky at 510; then quiet from 516 to his rise at 532.
- Bishop of Suffering: 1500 HP (was 1100; 1800 was too hard on Dec 13).
- Grenades (3 each): north aisle 120 (84,13), balcony 200 (72,7), singers' loft 265 (137,7), sacristy 315 (131,19), vestry 375 (73,21), churchyard 425 (61,23), plus the crypt's three. Tower foot medkit moved to the middle of the altar, step 96 (97,16).
- Tested by warping and autoplay (god): loft and sacristy music right, the Hell Knight fight, crypt ambushes and knocks, Bishop 1500. No errors.

Dec 15 (Dave approved): new Sacristy music
- "What the Cupboards Keep": solo cello, very slow long notes with silences, low organ and string drone, guilt and secrets (Dave's answers 1B 2B 3A 4A). Composed for the game (mido + fluidsynth FluidR3_GM, D minor, 89 s), saved as sounds/music/h_sacristycello.mp3 (in sounds/music/bundle2.js). Sample, MIDI and compose script: samples/sacristy-cello-sample-1.*. roomAudio Sacristy = h_sacristycello. The Vestry keeps h_sacristydark until its own new track is approved. h_sacristy and h_sacristydark files kept.

Dec 15 (Dave approved): new Vestry music
- "The Council Sits": dark, low harpsichord passacaglia on a falling lament bass (D C Bb A), 60 BPM in 3/4, soft low wood-block tick on each beat, judgment (Dave's answers 1B 2A 3B 4B; sample 1 was too bright, sample 2 is an octave lower and low-passed at 2.8 kHz). sounds/music/h_vestry.mp3 (in sounds/music/bundle2.js). roomAudio Vestry = h_vestry. h_sacristydark no longer used (file kept).
- Dec 15: Sacristy track re-rendered with smooth swells (Dave heard stepped fade-ins); same notes. Also used for the churchyard sample 2.

Dec 15 (Dave approved): new Churchyard and Mausoleum music
- Churchyard: "No One Comes Here", bowed bass, cellos and low strings in slow swells on bare fifths with silences, muffled double-beat heartbeat drum (~48 BPM) that never stops (answers 1A 2D 3A 4C; sample 2, smooth swells). sounds/music/h_churchyard.mp3 replaces m_graveyard (file kept).
- Mausoleum: "Sealed In", 3 s soft low organ cluster, then low organ on dark chords with timpani and bass-drum war rhythm (answers 1B 2B 3D 4B). sounds/music/h_mausoleum.mp3, 43 s; room music now loops from 3.0 s (new MUS_LOOP map) so the quiet opening plays once per entry. Was silent before.
- Both in sounds/music/bundle2.js.

Dec 15 (Dave): area renames
- Haunted Salvation's "Singers' loft" is now "Choir loft" (areas, roomAudio, emitter area, ROOMFX, intro sentence, help page).
- Salvation's Bell Tower's "Choir loft" is temporarily "Unnamed gallery" (Dave's placeholder) so the two don't share a name (ROOMFX is keyed by area name). Dave will pick its real name later.
- Fix: the Choir loft's ghostly singing (gw_ghostsing) was silent in my earlier change because the game looked for it in sounds/music/. It is now listed with the other sounds, so it loads from sounds/ (sounds/bundle2.js for file://). Tested: plays at step 260.

Graft notes (Dec 15):
- Built on Dave's test 18 working copy; everything in it is kept. Changes above were merged in.
- Music: Sacristy h_sacristycello (Dave approved it after h_sacsuspense was made, as part of the new-music-for-every-area pass), Vestry h_vestry, Churchyard h_churchyard, Mausoleum h_mausoleum (was silent here). Choir loft keeps this build's h_ghostloft (same AlesiaDavina recording) with the muffled bell and rain. h_sacsuspense file kept, unused.
- Renames applied on top: Singers' loft -> Choir loft (areas, roomAudio, ROOMFX, creak emitter, help); Bell Tower's Choir loft -> Unnamed gallery.
- This build's intro (Dave's text) kept. The years line, freeze, panic crowd, warp, worshippers, tower door, dry grass, hymn wind-down, pigeons at the balcony stair are all unchanged.
- Congregation: the checkpoint fix (starting past the seal counts as done) added to this build's congTick; it also skips the crow so the nave music just plays. The "congregation is still" spoken line is removed.

- Fix found while testing the graft: h_ghostloft (Choir loft) and h_sacsuspense were missing from sounds/music/bundle2.js, so when the game is opened from the folder (file://) they never loaded and the room fell back to the old synthesized music ("Hangar Grind" in the loft). Both added to the bundle, and rooms with recorded music now never fall back to synthesized music.
- Tested on Normal with autoplay weapons in god mode, gate to Beneath Salvation: Tower foot and nave silent until the congregation fell, then h_nave; Balcony h_gallerygreek; Choir loft h_ghostloft; Sacristy h_sacristycello; Vestry h_vestry; Churchyard h_churchyard; Mausoleum h_mausoleum; Crypt h_cryptdark. No errors.

Dec 15 (Dave): test 19 = test 18 working copy plus everything grafted above. From now on this is the base (project files haunted-salvation-game/).

Dec 16 (Dave): checked the build against Dave's 72-hour change notes (haunted-salvation-changes-last-72h.md). Everything in the notes was already in test 19. Only help-page follow-ups were missing:
- The ghostly singing (AlesiaDavina, Pixabay 188635) now has the linked Pixabay credit like the other sounds.
- The Bell Tower level's descriptions now say "Unnamed gallery" where they said "choir loft", matching the rename.

Dec 16 (Dave approved all fixes from the gameplay review): working copy after test 19, no zip yet. Backup of the test 19 index.html, help.html and README.txt: haunted-salvation-game-before-review-fixes/.
- Shells bait moved out of the pews (step 66) to just inside the west door (38,16), step 37, where the retreat is meant to happen.
- Nave widened: pew rows 15 and 17 opened from x 60 to 85, so the nave is three squares wide there (center aisle plus a pew row each side). Route and step numbers are unchanged. New level field hall [[60,15,85,17]]: no alcove chimes inside it.
- Congregation now rises in three waves (6, 7, 7; Easy 4, 4, 4) from the side pews, picked around wherever the player is standing: the first wave 2 to 7 squares away and ahead, the first one closest; then 2 to 8; then 3 to 14. The next wave rises 2.5 s after the last one is down, or after 25 s. New congregation fields waves, easyWaves, pews, waveRange, waveRest, waveMax.
- After the congregation: up to 4 phantom pew creaks (the same creak files) 3 to 5 squares behind the player, every 12 to 20 s, from step 57 to 102. Nothing rises. Not played if you start past the seal.
- Ammo: grenade boxes at the balcony (72,7), choir loft (137,7), vestry (73,21) and crypt (128,24), (126,27) are now shells (8). Grenades left: north aisle 120, sacristy 315, churchyard 425, crypt 484.
- Medkits added: choir loft (148,7) step 276, vestry (53,21) step 395.
- Double-barrel moved to the altar (96,16) step 95, beside the medkit; its old sacristy spot (106,21) is now shells.
- Vestry ambush (new level field events): the crackling candle at (65,21) goes out at step 384 (new emitter option until). 3 s later a Risen worshipper comes out of a new shelf pocket at (61,20), another rises behind at (68,21), and a shotgunner appears at (56,21).
- Choir loft scare (events): at step 268 the loft music cuts (80 ms fade), a creak (hs_creak1) sounds overhead 1.2 s later, and 2 s in two imps appear 3 and 4 squares behind the player. The music comes back once both are dead.
- Churchyard prowler (new level field prowl): from step 426 to 444, the hellhound's own idle voice (FreeDOOM dsdmact, pitch 1.45, the same sound the hellhounds use) circles the player 6 squares out every 3 to 5 s, before the hellhounds at 456.
- New difficulty Hard (internal key tough) between Normal and Bedlam: damage x1.3 (Normal is x0.65, Bedlam x2.7), 100 health, medkits 25. Everything else follows Normal (puzzles, Bishop strikes). No Bedlam wound effects.
- Low-health breathing on Easy, Normal and Hard: below a quarter of your health you hear your character breathe hard (the pc_m/pc_f breath recordings, b_breath for the default voice), faster and louder as health drops. Bedlam keeps its own.
- Kill counter: ambush enemies now count toward the total (kills no longer run past it).
- Aiming: an enemy diagonally next to you can now be hit whichever way you face (needed now that the pews let enemies stand beside you).
- Help page updated (Hard, breathing, waves, west-door shells, double-barrel on the altar, loft scare, vestry ambush, prowler).
- Tested in headless Chrome with autoplay weapons (the bot does not retreat), gate to Beneath Salvation, no errors. Normal: 282 damage, 7 would-have-died hits, all in the congregation (was 594 and 74). It beat the Bishop with the double-barrel and 19 shells left (before: out of shells, pistol). Easy: 83 damage, never close. Hard: 638 damage, 38 would-have-died hits. With the bot made to retreat to the west door on Normal, the congregation did 12 damage but used 37 of 38 shells.

- Dec 16 (Dave): Hard removed again. Bedlam replaced Hard, so the difficulties stay Easy, Normal and Bedlam. Low-health breathing stays on Easy and Normal.

Dec 16 (Dave): flesh hit for your shots
- "HTF Flesh Impact 1" by Randy Jr (ragecore29), Pixabay 480118, copied unchanged as sounds/hs_flesh.mp3 (in SAMPLE_NAMES and sounds/bundle.js). Original also saved in project files as ragecore29-htf-flesh-impact-1-480118.mp3.
- It replaces the computer-made flesh hit when your bullets or pellets land. New table FLESH in index.html gives each enemy type its own version of the same file: playback rate, lowpass and gain. Zombies about normal pitch; shotgunners, chaingunners a touch lower; Risen worshippers lower and slightly muffled; imps, hellhounds and lost souls higher and lighter; pinkies, ogres, cacodemons lower; Hell Knights, heretics, barons, the Drown Bellman, the Bishop and the other bosses lowest and most muffled; mechanical bosses lowest of all. Each hit varies by up to 4% in pitch. Falls back to the old sound only if the file fails to load.
- Credited on the help page. No sample made (Dave didn't need one). Tested over http and file://: the file loads and the congregation fight ran with no errors.

Dec 17 (Dave): the years line ("{years} years have passed since these walls have seen comfort, light, and life.") moved back from entering the nave (step 36) to the freeze in the screaming-crowd scene: spoken and shown 0.5 s after the scene starts at step 56, during the 3.5 s freeze (congregation sayAt/sayDelay removed, sayT 0.5). Still once per life. The alcove tip is already held back near the scene, so it can't talk over the line. Help text moved to match.

Dec 17 (Dave): Risen worshipper groan replaced
- "Dragging dropping chains prisoner foley 07" by freesound_community, Pixabay 62262, copied unchanged as sounds/hs_wchains.mp3 (27.8 s, in SAMPLE_NAMES and sounds/bundle.js; original saved in project files). It replaces the FreeDOOM zombie idle (dsposact) as the worshipper's idle and search sound (EN.Z vs.idle and vs.search, gain 1.6), played whole from the worshipper's position, so the chains move with it.
- A worshipper won't start its chains again until the last run has finished plus 4 s. New def field vsCap 2: at most 2 worshippers drag chains at once, so 20 of them don't become a wall of chains. When a worshipper dies its chains fade out over about half a second.
- Credited on the help page. Tested through the congregation: never more than 2 at once, chains stop when they die, no errors.

Dec 17 (Dave): Risen worshipper claw hit replaced
- "Bone Crack Horror" by Universfield, Pixabay 352450, copied unchanged as sounds/hs_wclaw.mp3 (1.1 s, in SAMPLE_NAMES and sounds/bundle.js; original saved in project files). EN.Z hitSnd hs_wclaw, gain 1.6, in place of the FreeDOOM bite/claw (dssgtatk, dsclaw), the same way the Bishop has hs_bishop_thud. Credited on the help page.
- Tested through the congregation on Normal: it played on all 21 claw hits, no errors. The worshipper's last stock sound is its claw swing (FreeDOOM dsskeswg).

Dec 17 (Dave): Risen worshipper claw swing replaced
- The FreeDOOM skeleton swing (dsskeswg) is gone from the worshipper. As it winds up a swipe, a quick bone rattle plays from its position instead: one of Dave's own bones01, bones02 or bones03 at random, whole (not cut), sped up 1.25 to 1.4 times, gain 1.1. New def fields swingSnd, swingG, swingRate. It still warns you a moment before the claws land.
- Tested through the congregation on Normal: 24 rattles, no errors. The Risen worshipper now has no stock sounds left. Only your shots hitting it, which every enemy shares, use the new HTF flesh impact.

Dec 17 (Dave): Bishop death transition redone (parts 1 and 2; the new wind waits for Dave's OK on the sample)
- When the Bishop of Suffering dies, the drag starts 1 s later wherever the player is in the crypt (suckIn.after, default 1): movement locks, "A howling wind drags you toward the hole!" is spoken and shown, and the player is pulled one square every 420 ms along the shortest way to the hole (the exit at (110,28)), through the Bishop's spot if needed, then falls into Beneath Salvation. Before, nothing happened until you walked to step 537.
- The generic "The Bishop of Suffering is dead. The exit is open." line no longer plays here (it talked over the wind line 2 s after his death).
- Walking past step 537 while he lives still throws you back.
- New option suckIn.fallFade (seconds): fades the wind out as you fall and moves on that long after, instead of waiting for the whole wind file to finish. Not set yet; it's meant for the new, longer wind.
- Wind sample for Dave: samples/suckin-wind-sample-1.mp3 = w_ghostwind (LoLa Joy "Ghost", Pixabay 362047, unused since the nave), whole, with a 4.5 s stone-crypt reverb tail (made from decaying noise, not a recording) mixed under the dry sound, peak -1.4 dB, 32 s.
- Tested by warping in god mode and killing him with the player at steps 518 and 536: pulled from both, the line came at 1.0 s, fell into Beneath Salvation, no errors.

Dec 17 (Dave approved the wind sample): the Bishop death drag now uses sounds/hs_suckwind.mp3 (the approved samples/suckin-wind-sample-1.mp3: w_ghostwind, LoLa Joy "Ghost", Pixabay 362047, whole, with the stone-crypt echo), gain 1.7, in SAMPLE_NAMES and sounds/bundle.js. w_harsh no longer used here (file kept).
- It is not faded or cut: the game moves into Beneath Salvation 1.6 s after the fall (suckIn.carry) and the wind keeps playing to its end over the loading screen and the start of Beneath Salvation. fallFade (a 3 s fade) is still in the code but not set.
- Fall line is now "The ground gives way. You are dragged down into Beneath Salvation." (suckIn.fallSay; was "You fall into the dark beneath Salvation.").
- Tested: wind starts with the drag, played its full 32 s across the level change, no errors. Help text updated.

Dec 17 (Dave): Beneath Salvation start: the door closing (castle_door at (4,58), 0.8 s after the start) is removed, since you arrive by falling down a hole. A fall/landing sound from Dave goes in its place next.
- Landing sound: "Heavy Object Falling" by DRAGON-STUDIO, Pixabay 515261, copied unchanged as sounds/hs_landing.mp3 (3.8 s; in SAMPLE_NAMES and sounds/bundle.js; original saved in project files). Plays once at the player 0.2 s after Beneath Salvation starts, where the door used to close (emitter at the start cell (3,58), atPlayer, gain 1.2). Credited on the help page.

Dec 17 (Dave): Beneath Salvation, drowned stair into the bone choir
- The cave drip room wrapper (hs_cavedrip, solarmusic, Pixabay 114694, gain 1.3) now carries on into The bone choir without restarting: full for its first 6 steps (24 to 30), then fades evenly to silence by step 48. roomAmb 'The bone choir' uses the same file with the curve [[24,1],[30,1],[48,0]].
- No door creak between the two areas any more (new level field noDoor ["The bone choir"]; the engine played its doorway creak cc_creak at every area change).
- A short stone stair down into The bone choir (4 steps, (15,46) to (15,43), steps 24 to 27; stairs -1, recorded stone steps, "Stairs down."), so it reads as a built room below the open cave. Route and step numbers unchanged.
- Tested walking from the start: wrapper held at 1.3 to step 31, faded to 0.03 by step 52, no creak, "Stairs down." at step 24, no errors.

Dec 17 (Dave: the Bishop is too weak, especially with a lot of grenades)
- Bishop of Suffering 1500 -> 2400 HP on every difficulty, and he takes half damage from grenade and rocket blasts (new def field blastMul 0.5; a direct grenade now does about 70 instead of 140). His ward (60% damage while his raised dead stand) and his phases at 50% and 25% are unchanged.
- Test from the crypt with 40 shells and 15 grenades, Normal, autoplay weapons: before, he died in 32 s and the player took 57 damage; now 61 s, 132 damage taken with 7 would-have-died hits, and the bot ran out of shells and finished him with the pistol. No errors.
- Dec 17 (Dave): Bishop set to 2000 HP (half blast damage kept).

Dec 17 (Dave): more minions in the Mausoleum fight (Hell Knight stays 400 HP)
- Three pinkies added as ambushes: two charge in from the churchyard side ahead at (92,23) and (93,23) at step 448, with the imp, and one comes in behind you from the knock door end at (82,23) at step 449. The fight is now Hell Knight, 2 zombies, an imp and 3 pinkies.
- Test from step 440 on Normal (30 shells, 6 grenades), autoplay weapons: about 20 s of fighting, 50 damage taken, no near-deaths, no errors.

Dec 17 (Dave): test 20 = test 19 plus everything above since test 19 (review fixes, flesh hit, worshipper chains/claw/bone swing, years line at the freeze, Bishop drag from anywhere with the ghost wind and new fall line, Beneath Salvation landing/cave wrapper/stair, Bishop 2000 HP with half blast damage, Mausoleum pinkies). test-builds/haunted-salvation-test-20.zip.

Dec 17 (Dave, after test 20: the crypt was too turny to follow the Bishop fight): crypt rebuilt as one straight hall
- From the crypt door (108,28), step 477, the crypt now runs straight east along row 28 to the hole at (178,28), step 547. No turns after the stair and the reliquary lock. Step numbers are unchanged (checkpoint 477, Bishop rises at 532, suck-in 537), so the length is the same.
- The last 31 squares (x 148 to 178, steps 517 to 547) are a 3-wide burial hall (rows 27 to 29), route down the middle, so his raised dead have room to rise around him (no alcove chimes there: hall field). He rises 3 squares straight ahead at (166,28) and throws you back 4.
- The map is now 182 wide (padded with wall). The old winding crypt cells are walled off; its interior stair marks are removed.
- Everything in the crypt moved to the same step on the new hall: grenades 484, shells 505 and 510, medkits 528 and 543, candles, torches, chains, bones and the stone grind, with their sounds just off to the left or right of the hall. The crosier knock comes from his spot (166,28). Tomb ambushes keep their steps (zombies 486, imps 498, pinky 510) and appear 4 to 5 squares ahead of you.
- Tested from step 478 on Normal with autoplay weapons: ambushes, the rise, a 40 s fight straight ahead, the drag and the fall into Beneath Salvation, no errors.

Dec 18 (Dave: only the Bishop's section should be straight, not the whole crypt): the crypt layout is back as it was up to step 515 (stair, reliquary lock, tomb passages, ambushes, all as before), map back to 166 wide.
- From step 516 (125,32) it is one straight hall west along row 32 to the hole at (94,32), step 547. Steps 520 to 547 (x 94 to 121) are 3 wide (rows 31 to 33, route in the middle; hall field, no alcove chimes). The old winding cells after 515 are walled off and their stair marks removed.
- The Bishop rises 3 squares ahead at (106,32) when you reach step 532 and throws you back 4. Medkits at 528 (113,32) and 543 (98,32). The two torches from that stretch moved to steps 524 and 531 beside the hall; the crosier knock comes from his spot.
- Tested from step 478 on Normal, autoplay weapons: old crypt passages and ambushes, then the straight hall, his rise, the fight, the drag and the fall, no errors.

Dec 18 (Dave): Choir loft music is now gw_ghostsing, the exact unchanged upload of AlesiaDavina "Ghost Atmosphere: Ghostly Singing" (Pixabay 188635), instead of h_ghostloft (a re-encoded copy of the same recording). The loft scare still cuts it at step 268 until the two imps are dead.

Dec 18 (Dave): Choir loft
- The choir echo (y_choirecho, AYBORN_MEDIA, a Bell Tower sound) no longer plays in Haunted Salvation's Choir loft. The file stays for the Bell Tower.
- The ghostly singing (gw_ghostsing, AlesiaDavina 188635, unchanged) now wraps the whole loft as a room sound (roomAmb, not positioned, on the sound bus at gain 1.0, so not affected by the music volume), fading in on entering and out on leaving, instead of playing as room music on the quieter music bus. About 15 dB louder than before. roomAudio Choir loft is now null (no music on top).
- The loft scare still cuts the singing at step 268 (80 ms) and brings it back (smooth 1.2 s rise) once both imps are dead.

Dec 18 (Dave picked two Beneath Salvation scene ideas: the sunken bells and the river of names). Built with sounds already in the game; new sounds wait for Dave.
- Sunken bells (steps 96 to 168), new level field bells: the 3 random u_bellsunk emitters are replaced by one toll that plays every 9 to 13 s at a point on the route ahead of you, 14 squares ahead at first and 2.5 squares closer each toll, down to 3. It resets if you leave the area.
- Shooting within 2.5 squares of one of the three bells ((28,22), (18,14), (25,5)) strikes it: the church bell (x_churchbell, freesound_community, Pixabay 5993) rings loud from the bell, then your ears ring and hearing dulls (earHit, the BFG ear ring w_earring), and noiseAlert(24) wakes everything nearby. Each bell can be struck once every 6 s. bellShot() is called from fire().
- River of names: the vestry's page turns (hs_page1 to 3) play along the river at (46,19) and (44,32), every 7 to 12 s within 6 squares, river area only.
- Waiting on Dave's Pixabay finds: water lapping at the bells ("water lapping"), whispered names along the river ("whisper"). The voice saying the player's name was dropped (no character names, and a computer voice would sound wrong).
- Tested from step 94 with autoplay weapons: tolls at 14, 11.5, 9, 6.5, 4, 3 squares ahead, two bells struck by gunfire with the ear ring, pages along the river, no errors. Help text updated.

Dec 18 (Dave): water lapping and river whispers in Beneath Salvation
- New hs_lapping: freesound_community "lapping gurgling under dock 05" (Pixabay 62167), raised 9 dB (peaks -1.6 dB, no clipping). One loop at each sunken bell ((28,22), (18,14), (25,5); emitters on the walkable tiles beside them), gain 0.85-0.9, heard within 9 squares. Original upload kept in project files. Credited.
- New hs_riverwhisper: the bone whispers recording (freesound_community 56253, already in the game as gw_bonewhispers) evened out with a gentle compressor and raised 12.4 dB, so its average level matches the river (about -23 dB, peaks -2.1 dB). Loops at the two river spots (46,20) and (45,33), gain 0.55 and 0.5 (second one slightly slower), just under the river (0.7 and 0.65), within 10 squares.
- Listening samples (simple mixes at the game gains, not game recordings): samples/river-whispers-sample.mp3 and samples/bells-lapping-sample.mp3.
- Tested from step 94: lapping starts at steps 102, 122 and 139, whispers at 175 and 206, no errors.
- Help page: credit for the whispers recording (56253) added; it was missing.

Dec 18 (Dave): sacristy wardrobe and vestry quill
- New hs_wardrobe: freesound_community "Wardrobe door" (Pixabay 94773), unchanged. Plays once as you reach (138,19) in the sacristy (about step 309), from the north wall just ahead at (136,18.2), gain 1.6. Credited.
- New hs_quill: freesound_community "Writing with pen" (Pixabay 55361), unchanged (80 s). Loops at a vestry desk (87,21), sound at the north wall (87,20.3), heard only within 4 squares (about steps 357 to 365), gain 1.2. Credited.
- Original uploads kept in project files. Tested with autoplay weapons from step 300: wardrobe at 307, quill at 357, no errors.
- New hs_register: freesound_community "Flipping through book" (Pixabay 73649), raised 10 dB (it was very quiet; peaks -2.7 dB, no clipping). The parish register on the south wall (86,21.8), across from the quill desk, leafs through its pages every 14 to 22 s within 7 squares, vestry only, first one 0.5 to 1.5 s after you come near. Tested: plays at step 366, no errors. Credited.
- New hs_silver: photos_ "Metal Clink" (Pixabay 415813), unchanged (already at full level). The church silver in a vestry cupboard on the north wall (72,20.3), between the mice and the candle, clinks every 10 to 18 s within 6 squares, vestry only (Dave put it in the Vestry). Tested: plays at step 372-374, no errors. Credited.
- Dec 18 (Dave): hs_silver moved from the Vestry to the Sacristy, on a shelf on the north wall at (125,18.3), about step 321, area Sacristy, same timing. Tested: plays at step 318, no errors.
- New hs_chest: freesound_community "Trunk" (Pixabay 84954), unchanged. The vestry parish chest lid creaks open once as you reach (74,21), from the south wall just ahead at (72,21.8), about step 373, gain 1.3. Derelict Estate's attic trunk isn't part of this game's files, so this is a new file. Tested: plays at step 373, no errors. Credited.

Dec 18 (Dave): Heart of Salvation rework, part 1: wake voice-over
- New hs_heartvo: AlesiaDavina "Female Vampire Voice: Your Heartbeat Is a Symphony" (Pixabay 554049), unchanged (9.2 s). Plays once when the Heart of Salvation wakes (new enemy fields wakeVo, wakeVoG 1.4, wakeVoDuck 0.3), dry and centred on the UI bus, so it is not ducked. Everything else (world sounds, room music, boss music) ducks to 30% for exactly its length, then comes back over about 1 s. duckNow() is held off while it plays (voHold). The spoken wake line now waits until the voice ends.
- Tested from step 330: the Heart wakes at step 333, voice plays, duck holds at 0.30, wake line follows 9.5 s later, no errors. Credited.
- Waiting on Dave for the heartbeat and the other Heart sounds.

Dec 18 (Dave): Heart of Salvation rework, part 2: the heartbeat
- New hs_heartbeat: Universfield "Heartbeat Single" (Pixabay 383748), unchanged; played from 0.2 s in (skips the leading silence).
- New level field heartBeat {snd, type "N", g 2.2, fadeIn [300,310], slow 1.45, half 0.8, fast 0.34, offset 0.2} and heartTick(): the single beat repeats as a room wrap, centred and not positioned (own gain into sfxBus, so it gets the chamber's reverb and ducks under the wake voice-over). It fades in over steps 300-310 and beats every 1.45 s above half health, 0.8 s at half, then speeds up toward 0.34 s as health nears zero. Timed on the audio clock. It stops dead the moment the Heart dies (gain cut to 0, no tail).
- The old u_heart loop emitter at (37,78) is removed from the map (file kept).
- Tested from step 330 with autoplay weapons: 1.45 s steady to half, 0.75 s at 46%, 0.55 s at 27%, 0.35 s at 3%, last beat at 0% then silence. No errors. Credited.
- Still to come from Dave: the Heart's death scream.

Dec 18 (Dave: "make the Heart of Salvation stupid hard")
- EN.N: hp 1900 -> 2800 (Easy still x0.6 = 1680), grenades half damage (blastMul 0.5), homing speed 4.8 -> 5.4, damage 9-16 -> 11-18, cooldown 2.0-3.0 -> 1.5-2.3 s, volley 3 -> 4 (gap 0.35 s), pain chance 0.08 -> 0.04.
- Summons at 80, 55, 30 and 12% (was 60 and 30): lost souls + heretic, Hell Knight + souls, two heretics + soul, three souls + hellhound (one more of each on Bedlam).
- New fury field: below 30% (Normal and Bedlam only) cooldown 0.9-1.4 s, volleys of 5 (gap 0.28 s), homing speed 6. Per-enemy copy of def, so EN.N is untouched.
- Autoplay bot (stands and shoots, never retreats) on Normal from step 300: old Heart died in about 70 s with 640 damage taken; new Heart about 255 s with 5,500 damage taken (bot kept at 1 HP by the sim). A 3,200 HP version was tried first and cut to 2,800 because the fight ran past 4 minutes for the bot.

Dec 19 (Dave): Bone Choir music, sunken bells fixes
- New room music h_bonechoir "The Bone Choir" (original; Dave approved sample 5): dry, crackly xylophone call (FluidR3 xylophone, no reverb, bitcrush grit, low-passed) answered a beat later by a choir made from one sustained note of y_choirverb, re-pitched with formant preservation (rubberband) into 4 detuned voices + 2 lower; synth pad, synth bass, soft kick and wood block. Opens with the call-and-answer stanza (1-bar intro, B, A, B, outro), 79 s, looping. Made at 80% volume (Dave) so bass and beat sit back. sounds/music/h_bonechoir.mp3 (in sounds/music/bundle2.js, which serves sounds/music/h_* over file://). roomAudio "The bone choir" = h_bonechoir. Scripts and MIDI: samples/bone-choir-sample-5-compose.py, bone-choir-sample-4-choir-render.py.
- Sunken bells: on entering (step 96) a line explains the bells: "The sunken bells. When the flood swallowed the old church, its bells tore loose from the tower and sank down here with the drowned. They still toll for them." (bells.say, once per run).
- Gentler ear ring when you strike a bell: earHit takes a strength (bells.earS 0.4): ring about 8 dB quieter, hearing dulls only to about 2 kHz instead of 450 Hz, and recovers in about 2.7 s instead of 6.7 s. The BFG keeps the full ring.
- Water lapping along both walls at hip height: new bells.walls {snd hs_lapping, g 0.55, h -0.6, side 0.9}: two loops (started at different points of the file) on panners kept 0.9 squares to your left and right, 0.6 below ear height, for the whole sunken bells area (steps 96-168), fading out as you leave. The three loops at the bells stay.
- Tested from step 92: line at 96, ear ring at 0.4 strength, wall loops follow you from 96 to 168 and stop after; Bone Choir plays from step 24 to 96 over http and file://. No errors.
- New room music h_sunkenbells "Hymn for the Sunken Bells" (original; Dave approved sample 5): slow D minor chorale on tubular bells (with a late, flat second bell) and low organ, played twice (150 s). Fixed underwater muffle (lowpass 1100) with echo; the drowning is pitch only: a waver that speeds up and deepens to most of a semitone by 80 s and never recovers, and a slow sink of about 45 cents flat by the end. No filter sweeps, crackle or flanger (Dave). sounds/music/h_sunkenbells.mp3 (in sounds/music/bundle2.js). roomAudio "The sunken bells" = h_sunkenbells. Scripts: samples/sunken-bells-sample-4-compose.py (MIDI) and sunken-bells-sample-5-waver.py. Tested over file://: plays from step 99 to 168; the Drown Bellman fight still switches to the synthesized boss track (no boss track set for this level). Bubbles wait for a Pixabay sound from Dave.
- Dec 19 (Dave: fewer bells in the sunken bells): the approaching toll now sounds exactly three times per run, at steps 100, 126 and 152, 14, 9 and 4 squares ahead (new bells fields tollAt/tollD; the timed every/far/near/shrink fields removed), gain 0.95 -> 0.75. The two singing bowls (x_bowl at step 118, u_bowlrev at 136) are removed from the map (files kept). The struck bell (x_churchbell) is 3 dB quieter (strikeG 2.4 -> 1.7), still wakes everything nearby. Hymn, the three strikeable bells, wall lapping and the swinging bell hazard at step 92 unchanged. Tested: tolls at 100, 126, 152; two strikes; no errors.
- New hs_bubbles: KRNBEATZ "Bubble in water" (Pixabay 422579), unchanged (10 s). Played now and then, never looped (Dave), like something sinking: random emitters at the three sunken bells ((28,22), (18,14), (25,5)), sunken bells area only, within 9 squares, every 16 to 30 s, slightly varied pitch (rate 0.9-1.05). Tested over file://: bubbles at steps 114, 134 and 149, no errors. Credited (help page).

Dec 19 (Dave): the river of names now flows
- New level field riverFlow and riverTick(): instead of fixed loops, the river (u_river, 3 loops at rates 0.94/1/1.06, gain 0.8) is three moving sources 9 route-steps apart that travel along the route beside you (0.6 squares to the side) at 1.1 squares a second, wrapping from behind to ahead, so the water winds round every bend of the passages. Fades in and out over 6 steps at the area edges (164-244).
- Whispers (hs_riverwhisper) now drift with the current: every 6 to 12 s a whisper (a random 6-10 s stretch of the recording, fading in and out) rises 5 steps upstream and travels down the river past you; about 1 in 3 is drawn out (played 18% slower, 14 s, longer fades). At most 3 at once. Panners are pooled and reused.
- Removed: the two fixed u_river loops and the two fixed hs_riverwhisper loops. The constant Big River room wrap (w_bigriver) is lowered from 0.35 to 0.2 so the moving current leads. b_water, fountain, pages and ghost sounds unchanged.
- Tested over file:// from step 166 to 250: currents move with you, whispers spawn and drift, river stops after the area, no errors.

- Dec 19 (Dave): New room music h_rivernames "The Current Carries Them" (original; Dave approved River of Names sample 7): G minor harp ripple, cello theme, piano and bass, 84 BPM, gentle pitch waver; each turn ends with a G stepping down into a low C held about 1.5 s longer and fading. Cut to one 78.8 s loop with the reverb tail folded into the start, peak about -1.8 dB. sounds/music/h_rivernames.mp3 (in sounds/music/bundle2.js). roomAudio "The river of names" = h_rivernames. Scripts: samples/river-of-names-sample-7-compose.py and river-of-names-sample-1-waver.py. Tested over file://: plays from step 169 to 240, no page errors.
- Dec 19 (Dave): Balcony music is now h_balconytheme (Dave approved samples/balcony-no-chant-sample-2): Chorus of the Condemned with the low male chorus removed, a steady lyre figure per bar and a real flute theme (a+b, contrasting middle, theme returns), same low strings, tempo and 107 s loop. In sounds/music/bundle2.js. h_gallerygreek kept, unused. Tested over file://, no page errors.
- Dec 19 (Dave): Nave music reworked: h_navedark "The Forgotten Nave" (Dave approved nave-music-sample-8 with the guitar intro cut to one bar = samples/nave-music-sample-9). D minor, 66 BPM: guitar intro, quiet bassoon theme over darker chords (Dm Eb A7 Dm Bb F#dim7 Gm A7), guitar-led middle in G minor, theme returns with celesta, low organ pedal, gentle pitch waver; no cello, no stingers. 100 s loop, in sounds/music/bundle2.js. roomAudio Tower foot, Nave and altar room, Altar and North aisle = h_navedark (still silent until the congregation is dead). Old h_nave kept, unused.
- Dec 19 (Dave): Sacristy music is now h_sacristyworn (Dave approved samples/sacristy-worn-sample-1): What the Cupboards Keep with the old, worn treatment (samples/worn-treatment.py: detuned double, slow wow, tape-style saturation, fixed dull top end; no hiss or crackle). In sounds/music/bundle2.js. h_sacristycello kept, unused. Dave rejected the worn Vestry version; the Vestry keeps h_vestry.
- Dec 19 (Dave): Heart of Salvation boss music h_heart "The Organ That Beats" (Dave approved samples/heart-of-salvation-sample-21: D minor gothic organ lament, sinking keys, falling-down-the-well bridges, stingers that ring out, a final biggest stinger before the closing). New enemy field bossMusic (EN.N bossMusic:'h_heart') and bossWant(): during a boss with its own track, music is silent until its wake voice-over (wakeVo) has finished, then its track plays; other bosses (Drown Bellman) still use the level's bossAudio (synthesized track). Level field extraMusic:['h_heart'] on Beneath Salvation so it loads. In sounds/music/bundle2.js. In-game recording: samples/heart-of-salvation-in-game-recording.mp3 (no enemies but the Heart, which was kept from attacking; steps 294-351).
- Dec 19 (Dave): The Heart's music now wraps the room like the heartbeat: MUS_WRAP {h_heart:1.0} routes it through the world (sfx) bus with the room reverb at music gain 0.6 (scaled by the music volume setting), instead of the quiet, filtered music bus, so it plays clearly over the heartbeat after the vampire line (about 14 dB louder than before).
- Dec 19 (Dave): hs_heartcrack = "Stones Falling", Sound Effect by freesound_community (https://pixabay.com/users/freesound_community-46691455/) from Pixabay (file 6375), unchanged. EN.N wakeCrack: plays once at the Heart (positional) when it wakes; the vampire voice-over follows wakeCrackLead 3.0 s later (voHold keeps the music silent through both), then the Heart's music. Credited on the help page. Tested over file://.
- Dec 19 (Dave): Heart of Salvation voice. Pain hs_heartpain1-4 (the first 1.3 s of each scream, 0.3 s fade) and death hs_heartdeath (whole third scream, 8.1 s) from DRAGON-STUDIO's Female Zombie Screams (Pixabay 324744), each given AlesiaDavina's vampire voice tone (554049) with a fixed 30% linear-phase EQ (samples/heart-scream-graft-2.py, graft 1b-4b). EN.N vs: pain (random of 4, g 1.6, boss pain at most every 1.8 s), death (g 2.0), bump = hs_heartbeat thump (g 0.8). mute: sight, idle, search, attack, taunt, close, so the Arch-vile 'act' crackle (dsvilact, the chugging Dave heard), the vile sight, growl01 and the organ sting no longer play; the vampire line is its only sound on waking. Removed Beneath emitter ghost04 at (37,70) on the way into the Heart (file kept). Projectile attack sounds unchanged.
- Dec 19 (Dave): Heart of Salvation gurgle. hs_heartgurgle1-4 = pieces 2-5 of "Stomach Gurgle 1", Sound Effect by freesound_community (https://pixabay.com/users/freesound_community-46691455/) from Pixabay (file 75206), each given the vampire voice tone (554049) with the same fixed 30% EQ graft and peak-normalized to -1 dB. The recording's last 4 s of low thuds (mic bump) were dropped, and the last 2 s of piece 5 (a mic brush) were cut with a 0.15 s fade. New enemy field volleySnd/volleySndG: one of them, at random, plays at the Heart (gain 1.6) each time it starts a volley. In sounds/bundle.js.
- Dec 19 (Dave): Heart of Salvation roar. hs_heartroar = "Dragon Roar", Sound Effect by DRAGON-STUDIO (https://pixabay.com/users/dragon-studio-38165424/) from Pixabay (file 364478), given the vampire voice tone (554049) with the fixed 30% EQ graft and made about 5 dB louder with a gentle limiter (Dave approved samples/heart-roar-graft-2). New enemy field summonRoar/summonRoarG (1.8): plays at the Heart each time it calls a wave, in place of the estate laugh. Each roar gets a random pitch (0.92-1.06), a random length (3.2 s to the full roar) and a 0.8-1.6 s fade-out from that point, so no two are the same. In sounds/bundle.js.
- Dec 19 (Dave): Heart of Salvation flesh hits. hs_heartflesh1-3 from "Blade Piercing Body", Sound Effect by Universfield (https://pixabay.com/users/universfield-28281460/) from Pixabay (file 352462): 1 = the hit about 6 dB louder (gentle limiter); 2 = the same slowed to 0.75 speed (lower, wetter) with a little low end; 3 = the impact reversed as a suck-in into a shorter hit at 0.89 speed. 1 and 2 are cut at 0.95 s of the original (0.12 s fade) to remove a metallic clack at the end. New FLESH_SET table: your shots landing on the Heart play one of the three at random instead of hs_flesh, at their own pitch (+/-4%) with no lowpass (the Heart's FLESH entry, rate 0.6 and lowpass 1600, now only sets the gain 1.25). In sounds/bundle.js.
- Dec 19 (Dave): Heart of Salvation wake. No ducking under the vampire line any more (wakeVoDuck 1): the heartbeat and music are scene settings and play over everything at full level. The rock crack now fades into the line: the line starts 1.6 s after the crack (wakeCrackLead 1.6, was 3.0) and the crack fades out over its first 1.5 s (new field wakeCrackFade).
- Dec 19 (Dave): Heart of Salvation music 6 dB louder (MUS_WRAP h_heart 2.0, was 1.0). New field wakeRoar: the Heart roars (same randomized roar as its wave calls, now in function bossRoar) the moment the vampire line ends, together with the music starting.
- Dec 19 (Dave): Vestry music is now h_vestrylament "Lament in the Vestry" (Dave approved samples/vestry-lament-sample-2): an original slow sarabande in G minor over a lament bass, 1750s chamber style (clavichord with a soft waver, a low viola for the viola da gamba, a far-off flute), played softly and damped (slow pitch wow, dull top end, no hiss or crackle). Replaces h_vestry "The Council Sits" (file kept). In sounds/music/bundle2.js.
- Dec 19 (Dave): North aisle music is now h_northaisle "The Clock in the Aisle" (Dave approved samples/north-aisle-sample-4): original ticking-clock piece, fully dry (no reverb, chorus or doubled echo), notes about a quarter softer, slow worn pitch waver and a dull top end, about 7 dB under sample 3. Replaces h_navedark in the North aisle only (the nave, altar and tower foot keep h_navedark). In sounds/music/bundle2.js.
- Dec 19 (Dave): Upside-down chapel (Beneath Salvation, steps 240-299). hs_sanctusrev = Dave's Sanctus (Michael Mroziak / DOBCommunications, Pixabay 248264) played backwards, slightly muffled (lowpass 2.2 kHz), made a seamless loop; it follows you overhead (emitter over 3, like the balcony whispers) through the whole chapel, fading in over steps 240-243 and out over 296-299, g 3.5. hs_rainrev = rain.mp3 backwards and heavily muffled (lowpass 900 Hz) as outside rain through the walls, seamless loop, wrapping the room as the chapel's roomAmb (gain 5.0). Both originals unchanged and kept. In sounds/bundle.js.
- Dec 19 (Dave): Upside-down chapel ceiling. Pews creaking overhead: hs_pewceil1-3 = the existing bench creaks hs_creak1, hs_creak2 and cc_creak with a slight baked echo (140 and 290 ms, low), five random emitters along the chapel at height 3 (h 3), louder for the height (g 3.4, clear, near 6, every 8-15 s, pitch 0.94-1.04). Dripping from the ceiling: hs_driprev = y_droplets played backwards, five random emitters at height 3 (g 3.0, near 4, every 7-11 s) with the new emitter option dry: their own panner straight to the world mix, skipping the room reverb and echo, so the drips have no echo. Originals unchanged.
- Dec 19 (Dave): Upside-down chapel: the two u_rainup loops (at (47,50) and (48,63)) removed from the map; file kept. The chapel's rain is now only the backwards muffled hs_rainrev.
- Dec 19 (Dave): Upside-down chapel music h_chapelinverted "The Nave, Upside Down" (Dave approved samples/upside-down-chapel-sample-1: the nave theme inverted; celesta, steel guitar, low bassoon; quiet). In sounds/music/bundle2.js.
- Dec 19 (Dave): Enemies on the ceiling in the upside-down chapel. New level field upsideDown {from:240,to:300,h:2.5,g:1.3} on Beneath Salvation: any enemy or projectile standing inside those steps has its sound panner raised 2.5 above you (HRTF elevation) and made 1.3x louder for the height, so steps, voices, attacks, pain, death and projectiles come from overhead; they drop back to floor level outside the chapel. Gameplay and movement are unchanged. (setPos/ceilAt, enemy and projectile panners flagged __ceil.)
- Dec 19 (Dave): Upside-down chapel: when an enemy dies on the ceiling, its body falls and lands on the floor 1.5 squares in front of you 0.7 s later (ceilFall), using hs_landing (the Drowned stair landing, DRAGON-STUDIO 515261) pitched and weighted by enemy size: under 100 HP rate 1.25 gain 0.8, under 300 rate 1.05 gain 1.1, under 700 rate 0.9 gain 1.4, larger rate 0.78 gain 1.7 (times 1.2, +/-4% pitch).
- Dec 19 (Dave): hs_magicwind (Wind Magic 5, Yodguard, Pixabay 378630, unchanged; the file was already in sounds/) is back in SAMPLE_NAMES, the bundle and the help credits. New level field doorAfter {area:[sound,gain,delay]}: when the Upside-down chapel's exit door opens into the Heart of Salvation, the door creak plays first and hs_magicwind follows 0.9 s later, once, centred on you at gain 3.0 (louder than the ambience), as the turn back to right side up.
- Dec 19 (Dave): hs_magicrev = hs_magicwind (Yodguard 378630) played backwards. New 'enter' emitter option after:[sound,gain,gap]: the Upside-down chapel's entry door (d_open2 at (47,44)) now plays hs_magicrev once, centred on you at gain 3.0, as soon as the door sound finishes (2.6 s), as the turn upside down. In sounds/bundle.js.
- Dec 19 (Dave): Upside-down chapel enemies: the Lost Soul (54,61), Imp (47,66) and Ogre (36,61) replaced by Risen worshippers (Z), plus two more at (54,56) and (50,62): five worshippers on the ceiling at steps about 261, 266, 271, 278 and 294, led by the Heretic kept at the entrance (47,54). The nave's congregation, hanging upside down.
- Dec 19 (Dave): Heart of Salvation area: the random cc_drone emitter at (46,81) removed from the map; file kept.
- Dec 19 (Dave): Drown Bellman (the drowned bellman) footsteps hs_bellmanstep1-5 from "Footsteps Water 01", Sound Effect by freesound_community (https://pixabay.com/users/freesound_community-46691455/) from Pixabay (file 73731). Waveform analysis of the 53 s clip (94 steps): the 17-30 s stretch has low-frequency hum and 9-21 s a raised noise floor, so the five cleanest steps were taken (at 0.51, 1.80, 3.32, 7.53 and 47.15 s; 45-52 dB above the background, no hum), each 0.55 s with a short fade. Made heavier for the bellman: slowed to 0.78 speed (lower, slower slosh), +5 dB at 120 Hz, top end softened at 6 kHz, gently limited. EN.H stepSnd (random per step), stepG 1.8. Sample: samples/bellman-footsteps-sample-1.mp3.
- Dec 19 (Dave): hs_bellscrape = "Metal Scraping", Sound Effect by DRAGON-STUDIO (https://pixabay.com/users/dragon-studio-38165424/) from Pixabay (file 653002), unchanged (3.0 s). New enemy field moveSnd/moveG/moveLag: the Drown Bellman's bell scrapes the stone 0.35 s after a footstep, whole file, gain 1.4, slight pitch variation, never overlapping itself (0.4-1.6 s rest after each scrape).
- Dec 19 (Dave): hs_bellmandrip = "Water Dripping", Sound Effect by DRAGON-STUDIO (https://pixabay.com/users/dragon-studio-38165424/) from Pixabay (file 364450), unchanged (22 s). The Drown Bellman's idle voice (EN.H vs.idle, gain 2.2): water draining from his bell in slow drips, played in full, then at least 4 s rest. His other voice sounds are still stock for now.
- Dec 19 (Dave): hs_bellhit1 = "Metal Hit SFX", Sound Effect by Jurij (SoundReality, https://pixabay.com/users/soundreality-31074404/) from Pixabay (file 651867), unchanged (10 s with its ring). Drown Bellman melee: EN.H swingSnd ['hs_bellhit1','hs_bellhit2'] picked at random per swing (hs_bellhit2 to come from Dave; until then only 1 plays), gain 1.5, pitch 0.97-1.03, timed at the strike (new field swingAt 1.0 = end of the wind-up; default stays 0.6).
- Dec 19 (Dave): hs_bellhit2 = "Hit Metal Pipe", Sound Effect by Jurij (SoundReality, https://pixabay.com/users/soundreality-31074404/) from Pixabay (file 399088), unchanged. Now alternates at random with hs_bellhit1 on the Drown Bellman's swings.
- Dec 19 (Dave): hs_bellmansight = bellman-sight-sample-2 ("Male Horror Scream 08", Sound Effect by Universfield, https://pixabay.com/users/universfield-28281460/, from Pixabay, file 352438; slowed to 0.85, bell-partial EQ and convolved with the x_churchbell strike). Drown Bellman sight: EN.H vs.sight ['hs_bellmansight',2.4], replacing the stock sight. Credited in help.html.
- Dec 19 (Dave): Drown Bellman (drowned bellman) meeting line. New enemy fields meetSay/meetFreeze: as you come upon him, before he sees you, the line "The man who rang the old church’s bells and cursed them when the flood came. Now he wears the largest bell like armor..." is shown and spoken, and you (and the enemies) freeze for 1 s; then he sees you (sight shout). Once per run. His usual wake line waits until the meeting line has been read out.
- Dec 19 (Dave): hs_bellmanpain1-5 = five grunts cut from "Man grunt, struggling 2", Sound Effect by freesound_community (https://pixabay.com/users/freesound_community-46691455/) from Pixabay (file 68927), at 0.16/1.34/2.38/8.22/9.52 s, each with the death scream's stone-hall echo (samples/bellman-pain-make.py). Drown Bellman pain: EN.H vs.pain, one at random per hit, gain 2.0, 1.5 s rest. Credited in help.html.
- Dec 19 (Dave): hs_bellmandeath = bellman-death-sample-2 (samples/bellman-death-make.py): "Loud Object Falling Noise" by Alexander Jauk (https://pixabay.com/users/alex_jauk-16800354/, Pixabay 197027), heavier and rung through the church bell strike, then "Male Scream" by Universfield (https://pixabay.com/users/universfield-28281460/, Pixabay 121085) 0.45 s later with a stone-hall echo. Drown Bellman death: EN.H vs.death ['hs_bellmandeath',2.0]. Credited in help.html.
- Dec 19 (Dave): hs_bellmanattack1-2 = the two grunts of "Male Exertion Grunts 02", Sound Effect by Universfield (https://pixabay.com/users/universfield-28281460/) from Pixabay (file 352731), each with the death scream's stone-hall echo (samples/bellman-attack-make.py). Drown Bellman attack: EN.H vs.attack, one at random at the start of every wind-up (bell swing and stone pillar), gain 2.0; replaces the synthesized growl. He now has no stock or synthesized sounds left.
- Dec 19 (Dave): Drown Bellman HP 600, then a knockdown (new enemy field knockdown): when his 600 runs out he is knocked down instead of dying (hs_landing body fall, the big-body version, rate 0.78), says "The Drown Bellman falls.", lies still and can't be hurt for 3 s, then rises (bell scrape + attack grunt, "The Drown Bellman rises and circles you.") with 225 HP and circles you 2 squares out (new field circle {r,t}: circles for 2.5-4 s, attacks at once, circles again; leash 7 in this phase). He dies for good when the 225 runs out.
- Dec 19: so the Drown Bellman has room to circle you, his end of the sunken bells corridor is opened into a small chamber (rows 6-10, x 35-40 in Beneath Salvation); the route and its step numbers are unchanged.
- Dec 19 (Dave approved bellman-fight-sample-4): Drown Bellman fight music h_bellman "The Bell Beneath the Water" (original; samples/bellman-fight-sample-4-compose.py: tubular bells, drowned funeral brass hymn of trombones/horns/tuba that wavers and keeps sinking, steady timpani, no roll or crescendo; D minor 6/8, 40 bars). One 72.7 s seamless loop (reverb tail wrapped into the top), -16 LUFS. EN.H bossMusic 'h_bellman', in Beneath extraMusic and sounds/music/bundle2.js. Replaces the synthesized fallback for his fight.
- Dec 20 (Dave, test 22 notes): Choir loft singing kept stopping: the AlesiaDavina recording (gw_ghostsing, 188635) has silent pauses (1.9 s at 26.5 s, 1.6 s at 119.4 s, 1.6 s at the end/loop). New gw_ghostsing_loft = the same recording with only those silences closed up (0.35 s crossfades) and the loop seam crossfaded, 149.8 s; no singing cut. Choir loft roomAmb now uses it; gw_ghostsing kept.
- Dec 20: Drown Bellman noSynth:true: no synthesized or stock voice ever plays for him (his close-range growl, taunt and search had fallen back to the synthesized voice, since he has no recordings for those).
- Dec 20 (Dave picked "shield while defenders live"): Heart of Salvation ward 0.3 (takes 30% damage while any creature it summoned is alive; summoned enemies now carry owner = the boss that called them) and blastMul 0.25 (rockets and grenades a quarter). HP stays 2800. First shielded hit says: "The creatures it called shield the Heart. Kill them first, and your shots bite deeper."
- Dec 20 (Dave): Heart of Salvation mix: music +3 dB in game (MUS_WRAP h_heart 2.0 -> 2.83), heartbeat -3 dB (heartBeat g 2.2 -> 1.56, bump 0.8 -> 0.57). Still no ducking.
- Dec 20 (Dave): Beneath Salvation music after the Bone Choir +3 dB in game: new per-track table MUS_TRIM (h_sunkenbells, h_bellman, h_rivernames, h_chapelinverted 1.41), applied in roomMusPlay. Files unchanged.
- Dec 20 (Dave): h_chapelinverted another +7 dB in game (MUS_TRIM 3.16 = +10 dB total; its file is about 10 dB softer than the other tracks). Ambience left as is (Dave: no).
- Dec 21 (Dave): spent shotgun shells were silent: the shell code came over from Buried Recollections but its nine recordings (w_shell1-9, Foley Bullet Drop, freesound_community, already credited in help.html) did not. Copied from the live Buried Recollections game unchanged; added to SAMPLE_NAMES and sounds/bundle.js. Shotgun drops one shell after the pump, the double-barrel two as it breaks open; softer and duller on carpet and rugs, brighter on stone.
- Dec 21 (Dave): crypt entry zig-zag straightened. After the crypt stair (col 106 down to the reliquary door at (107,28)) the route used to stagger back up diagonally through (108,27)...(111,24) with 8 turns; it now runs straight east along row 28 to (112,28) and straight up col 112 to row 22: two turns, same 17 steps, so every step number (checkpoint 477, Bishop 532, suck-in 537, ambushes) is unchanged. Grenades moved from (111,24) to (112,24) (same step 485); the crypt bones emitter from (109,26) to (110,28).
- Dec 21 (Dave): Drown Bellman chase and rage (new enemy fields rage and lose). Keep more than 5 squares from him for 3.5 s and he rages: his shout (pitched down) and a bell clang, "The Drown Bellman rages and comes after you!", then he chases you anywhere (no leash), speed 1.2 -> 1.9, swings 18-33 (was 12-22), pillars 21-39 (was 14-26), faster attacks, and closes in to swing instead of raising pillars from afar. Rage lasts the rest of the fight, through the knockdown. If you still get more than 18 squares away and out of sight for 10 s he loses you: he goes quiet and the fight music stops; it returns when he sees you again (no repeated wake line).
- Dec 21: while raged, the Drown Bellman only gives up after 20 s far away and out of sight (10 s before the rage).
- Dec 21 (Dave): Zombies (z) now fight like the drowned bellman, without the circling: 10 HP, then knocked down (small body fall, hs_landing at 1.25 rate, quieter), 2.5 s down and unhurtable (auto-aim skips them), then they rise with a groan (their sight voice) and 15 more HP. Blown apart (40+ overkill, e.g. a rocket) they die outright. Rage: keep more than 5 squares away for 3.5 s and a zombie rages (its sight voice), then chases you anywhere at speed 2.1 (was 1.5) and shoots harder (6-15, was 4-10) and a bit more often; it lasts until it dies. Gives up after 10 s (20 s raged) when more than 18 squares away and out of sight. No spoken lines for zombies. Risen worshippers unchanged.

- Dec 21: The Heretic Lord is renamed the Drown Bellman everywhere the player sees or hears it (enemy name, wake, rage, fall and rise lines, help page credits). Internal id EN.H unchanged; the chapel Heretic enemy is unchanged.

- Dec 21: Heart of Salvation (Dave): pain screams now 2.6 (was 1.6) and death 3.2 (was 2.0), and both always get a voice slot even when many sounds play (new enemy field vsPri). Music and heartbeat are not ducked. New field tpBehind: once at 15% health the Heart cracks loose (hs_heartcrack where it was), and 0.7 s later reappears on an open square 1-3 squares from you, as far behind you as the room allows (hs_heartroar there, line "The Heart tears loose from the rock and appears behind you!"). It stays put there.

- Dec 21: Heart wake line: dropped "It never moves." (Dave).

- Dec 21 (Dave): Beneath Salvation. Drowned stair: its only enemy (zombie at (14,47), step 22) removed; it is now empty. Bone choir: lost souls added with a new level field diffFoes [[x,y,letter,minDiff]] (from that difficulty up). Bone choir lost souls total: Easy 6, Normal 9, Bedlam 12 (the original one at (21,44) plus 5/8/11 new, spread steps 29-93). Its imp, zombie and hellhound stay. Bone choir music and sounds unchanged. Kill counter counts them.

- Dec 21 (Dave): Bone choir is lost souls only: its imp (32,47), zombie (27,40) and hellhound (23,32) removed.

- Dec 21 (Dave): Upside-down chapel Heretic at (47,54) removed; the chapel is Risen worshippers only (5).

- Dec 21 (Dave): two pinkies just inside the upside-down chapel entry, (47,45) and (47,46), steps 243-244, on the ceiling like the other chapel enemies.

- Dec 21 (Dave): new body fall hs_bodyfall ("body fall", thekids15, Pixabay 195147, file unchanged; original in samples/src/). Used for the Drown Bellman knockdown (g 4.2, rate 0.78, heavier), zombie knockdowns in every level (g 1.7, rate 1.15, lighter) and enemies falling from the upside-down chapel ceiling (upsideDown.fall, fallG 2.5, size-scaled: worshippers lighter/higher, pinkies heavier). The file is about 6 dB quieter than hs_landing, so gains were raised to match. hs_landing stays for your own landing at the start of Beneath Salvation. Credited in help.html.

- Dec 22: iPhone fix for the character question (stuck on itch.io and GitHub Pages). Cause found: the question timed answers with the audio clock; when iOS leaves the audio context suspended or interrupted, that clock stops and every swipe was dropped silently (reproduced in an emulated iPhone with a suspended context). Fixes: the question (and the in-play yes/no question) now use the page clock; the "too early" guard is 1 s instead of 3; touch start and end now try to wake the audio whenever it is not running (also interrupted), plus a statechange retry; three real buttons (Male, Female, Default sounds) appear at the top of the screen during the question, so it works with VoiceOver; and a new main-menu choice "Your character's voice" (Ask me / Male / Female / Default sounds) lets you pick before starting, which skips the question. Last updated line now says test 25.

- Dec 22 (later): walked the whole phone path (Ready, double tap, character question, intro, 12 steps) in an emulated iPhone, test 24 and fixed copy, audio running and paused. Walking works in both; with the audio paused you walk in silence, which can feel stuck. Added: the first-play intro now tells touch players how to walk (swipe up to step, swipe up and hold to keep walking; a step cuts the intro short), any first step now cuts the intro short on every level (was echo levels only), and if the phone keeps the game sound paused after a touch, the speech voice says so (at most every 20 s) with what to try.

- Dec 22 (test 25): iPhone sound memory. Measured decoded audio (48 kHz float) at level start in test 24: about 910 MB Haunted Salvation, 795 MB Beneath, 483 MB Bell Tower (every level also loaded 19 sounds nothing plays, about 188 MB, and phones decoded 6 files at once). Changes: (1) SND_UNUSED: sounds no code or level uses are never loaded, on any device (no audible change). (2) Phones (MEMLOW: iPhone/iPad/Android/Mobile; localStorage hsgMemLow 1/0 forces it): a level's long sounds (8 s or more, table SND_SEC) and its area music load only near where they play (32 steps ahead, 15 behind) and are freed when you are well past (45 ahead / 28 behind); boss tracks load near their boss and stay while he hunts you; the intro track is freed once you start; voices of enemy types the level never has are skipped; 2 decodes at a time. Sounds whose place could not be worked out stay loaded for the whole level. Desktop loads as before. Phone peak now about 365 MB Haunted Salvation, 443 MB Beneath, 241 MB Bell Tower. (3) Loading report is honest: loaded, still loading, failed with the reason (download failed, could not decode, error 404), and how many wait until you are near; spoken at 20 s and again at 60 s if not complete; Options, Recorded sounds reads it and retries. (4) speak() resumes iPhone speech if it was left paused. SND_SEC must be regenerated when long sounds are added.

- Dec 22 (Dave: remove ducking for voice): the game never ducked for spoken announcements; the only voice duck was the boss wake voice-over default (0.3), now 1 (no duck) for any boss. The fade Dave hears under announcements on iPhone is iOS itself: Safari ducks all page audio, Web Audio included, while speechSynthesis talks and for about a second after (WebKit bug 278598, open, no page-side setting; navigator.audioSession.type does not change it).

- Dec 22 (test 26, Dave picked the George voice): pickup, health, ammo and weapon announcements are now whole recorded sentences (Kokoro-82M, voice bm_george, speed 1.1, en-gb; Apache 2.0, run with kokoro-onnx, MIT), played through the game's own sound (uiBus) so iOS no longer fades the game under them. 717 lines: "Medkit/Health bonus. Health N." (1-150) and "... Health already full.", every ammo pickup "X, plus N." and "X. Already full.", "You got the W!", "You don't have the W yet.", and "W, N ammo." / "W, empty." for every weapon and count (cells in steps of 20). All in one file, sounds/george.bin (9.8 MB, mono 48 kbps, one complete MP3 per line, byte offsets in GV_IDX in index.html), plus sounds/george.js for offline play. Only the bytes are kept; each line is decoded when spoken and at most 24 decoded lines are cached (about 7 MB), so phone memory barely changes. A message uses the recording only if every sentence in it has one and game sound is running; otherwise the device voice says it as before. Recordings and the device voice share one order: an interrupting line stops both, a queued line waits for the other to finish. Screen reader setting still wins (no recordings, no device voice). Help page credits Kokoro. Also in this build: boss wake voice-overs no longer duck anything (wakeVoDuck default 1).

- Dec 22 (test 27, Dave): Beneath Salvation's "upside-down chapel" is now "The Inverted Nave" everywhere (area name and every key that uses it: areas, roomAmb, roomAudio/music, emitter areas, room acoustics; level intro; help page), because Derelict Estate already ends in the Chapel. Music file and title unchanged (h_chapelinverted, "The Nave, Upside Down"). Drown Bellman is now spelled "Drowned Bellman" in all player-facing text. The Drowned Bellman is tougher: 900 HP in his first phase (was 600) and 400 after the knockdown (was 225), on every difficulty. The Hell Knight stays at 400.

- Dec 22 (test 28, Dave): Hell Knight (EN.K) 600 HP everywhere (was 400): placed ones in all levels, the Mausoleum rise and any summoned. No level overrides its HP. Heretic (EN.P) copies the Hell Knight but keeps its own 350.

- Dec 22 (test 29, Dave): more swinging crosses in Haunted Salvation, same behavior and sounds (pend kind "cross": x_swoosh1/2 swing, x_rope1-3 creaks, 9 damage if you stand under one as it passes). Altar doubled from 2 to 4: new ones at (91,16) step 90 and (100,16) step 99 (one step before the turn north), with the old ones at steps 93 and 97 (around the double-barrel and medkit, which stay on their own squares). North aisle gets 3 on the long straight of row 13, 13-14 steps apart so each is heard alone: (79,13) step 125, (66,13) step 138, (52,13) step 152. None sits on a pickup, an enemy start or the congregation fight (nave 56-89). No new sound files, so memory is unchanged.

- Dec 22 (test 30, Dave approved loading sample 2): Haunted Salvation's loading/intro music is now h_awaitdark "Awaiting Darkness" (samples/hs-loading-sample-2, original, D minor 84 bpm, clavichord ostinato, viola theme, flute; Vestry instruments and damping; 58 s loop; in game at -18.7 LUFS to match the old intro track, which it replaces). In bundle2.js for file:// and in SND_SEC. h_balcony "Gallery of the Condemned" is no longer used (file kept). Phone check: it starts about 1 s into loading, plays through Ready, and fades out when play starts (freed on phones as before).

- Dec 22 (test 31, Dave picked three scenes for Haunted Salvation; new level field scenes, code "Haunted Salvation scenes"):
  - Nave chandelier (72,16), 4 high over the aisle, only during the congregation fight: creaks (hs_creak1/2, cc_creak), chain clinks (hs_chain1-3) and crystal (chandelier, chandelier2) every 3.5-6.5 s. About 8 s into the fight a line says it is there and to shoot toward it. A shot of any weapon fired while facing it (same cone as aiming at a monster, within 16 squares), with no monster clearly nearer, strikes the chain ("You hit the chandelier chain." the first time; glass on the second). The third hit drops it: crystal, then 0.7 s later hs_woodbreak + mb_glass + hs_landing at the spot; it kills every monster within 2.5 squares and does 35 damage to you if you're under it; it says how many it crushed. Once per run.
  - Balcony footsteps below (steps 170-227): from the 3rd balcony step each of your steps is answered from the nave 9 squares below (ft_stone, as yours, muffled, 0.17 s late, fading in). When you stop after walking, they take one extra step, up to 3 times.
  - Stairs behind you (choir loft stair, steps 282-289): each step you take down is repeated 3 squares behind you, half a second late, with your own stair sound; then they stop.
  - Vestry scribe (step 359, two squares before the quill desk): the quill stops (emitter option stopOn), a chair creaks (hs_creak2, slowed; stand-in until Dave sends a chair-scrape sound), then wooden footsteps (ft_wf) come out from the desk and walk past you, back the way you came, and the old door (hs_olddoor, now loaded again) opens at the Vestry's east end. The quill never resumes that run.

- Dec 22 (test 32, Dave): the vestry scribe's chair is now hs_chair ("Sliding Chair", freesound_community, Pixabay 47711, file unchanged, 4.9 s: a slide back, a pause, a second slide; original in samples/src/), g 2.4, at normal speed, replacing the slowed creak stand-in. Timing: quill stops, chair starts 1.3 s later, footsteps start 6.2 s after the quill stops (just after the second slide ends), then walk past you and the old door opens. Credited on the help page.

- Dec 23 (test 33, Dave approved Beneath loading sample 2): Beneath Salvation now has loading/intro music (it had none): h_beneathload "The Heart Far Below" (working title; samples/beneath-loading-sample-2), a smaller sister of the Heart's "The Organ That Beats" (same theme, chords and 3+3+2 organ strike; G minor, 120 bpm, softer organ, strings, soft timpani, no stingers or trombones). In game as a 48.0 s seamless loop (reverb tail folded into the start), -19 LUFS like "Awaiting Darkness"; in bundle2.js and SND_SEC. Phone check: starts about 1 s into loading, plays through Ready, fades out when play starts. Salvation's Bell Tower keeps "The Wet Cloister".

- Dec 23 (test 34, Dave approved loading sample 4): Haunted Salvation's loading/intro music is now h_glasslullaby "The Glass Lullaby" (working title; samples/hs-loading-sample-4, original). It's a creepy 1750s lullaby in E minor, 6/8: musical glasses carry the tune over a low clavichord pulse, with an alto recorder the second time and no bowed strings. Twice it stops and one glass note sinks flat alone. It's a 47.4 s seamless loop at -19 LUFS, in bundle2.js and SND_SEC. h_awaitdark "Awaiting Darkness" is no longer used (file kept).

- Dec 24 (Dave: Female played the Default sounds): your character's cries were missing from Haunted Salvation since the split from Buried Recollections. The code was ported, but the 20 sound files never came, so both Male and Female always fell back to the Default (Freedoom) pain and death sounds (only the Bedlam breathing was right). Copied unchanged from the live Buried Recollections game: pc_f_pain1-6, pc_f_big1-2, pc_f_death1-2 and the same for pc_m_. Added to SAMPLE_NAMES and sounds/bundle.js. Credits were already on the help page.

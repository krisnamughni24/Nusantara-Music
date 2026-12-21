# Nusantara Music — gamelan piano

Nusantara Music (formerly Tabuh) is a browser game where you play Indonesian gamelan instruments like a piano. Notes fall toward a gold line, Piano Tiles style, while a gamelan orchestra accompanies you.

The whole game is a single self-contained file, `index.html`. It needs no build step and no server code. The icon files next to it (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-512.png`) give the browser tab and home-screen shortcuts the Nusantara Music logo; the SVG icon is also inlined in the page, so the tab icon shows even if only `index.html` is copied.

## Playing

- Open `index.html` in a modern browser, or serve the folder with any static host (Vercel, GitHub Pages, Netlify).
- **Main bebas**: free play in diatonic, pelog or slendro tuning.
- **Background tab**: the music keeps playing when you switch to another tab (songs, Dengarkan, and the gong accompaniment in free play). *Latihan* simply waits, since it waits for your strikes anyway. A *Main* run that was left in the background still finishes, but its score is not kept as a record. Phones may still silence the page when the screen locks or the browser is put away; that is up to the phone.
- **Player row**: while a song runs, the row under the bars has a round pause/play button, a scrubber, the time, the score (hidden in *Dengarkan*), a *Tempo* slider, and buttons to restart, stop (back to free play), hide the controls and open the settings. Pausing holds the picture still, with no window on top. Drag the white knob (or press ← / →, 5 seconds per press) to jump anywhere; the song continues from a little before that point. Notes you skipped over are not counted as misses, and a run that was moved is not saved as a record. *Tempo* (50–150%) changes the running song at once. After *Dengarkan* the song goes back to its start and waits there.
- **Recording (Rec)**: as in the Opera, *Rec* asks for *Audio saja* or *Video*; the button then shows the running time, and pressing it again stops. Every take of the visit stays in the *Rekaman* list with its own player and a save button (up to eight). A video take is the stage with its title and lyric strip, the falling notes, the bars and the player row, 1280 px wide with the game's sound; it holds still while the tab is hidden.
- **Hide and full screen**: the eye button (*Fokus*) hides the tools and the controls so only the stage and the bars remain (during a song the player row stays); *Layar* switches to full screen. Where full screen is not allowed (some embedded frames, iPhone Safari) the game hides the controls instead. A setting can hide the controls automatically while a song plays.
- **Lagu**: the button top-right opens the song sheet; pick a song, then choose how to play it. It also opens while a song is running: *Dengarkan* and *Latihan* carry on behind it, a scored *Main* run pauses, and closing it leaves the running song as it was. The choices are
  - *Main*: hit each bar as it reaches the line
  - *Latihan*: the song waits for the right bar
  - *Dengarkan*: the orchestra plays it for you
- Keys: `A S D F G H J` (or `1`–`7`) play 1–7, `Q W E R T Y U` play the high octave, `B N M` play low 5, 6 and 7. Space pauses and plays a song.
- **MIDI**: the *MIDI* button opens one window, as in the Opera. *Pilih berkas* loads your own `.mid` file (or drag one onto the page) and opens the song list, where you choose the track to play and the gamelan plays the others. *Simpan MIDI* saves the current song with its whole gamelan arrangement at the current tempo; pelog and slendro keep their tuning through pitch bend. Inside claude.ai the file travels in a `.zip`.
- **Ricikan**: choose one of 25 instruments to play. The bars change material to match (bronze, kettle gongs, wood, bamboo or strings).
  - Javanese gamelan: saron, demung, peking, slenthem, gendèr, gendèr panerus, bonang, bonang panerus, kenong, kempul, gambang, siter, rebab
  - Balinese gamelan: gangsa, kantilan, reyong, rindik, jegog (paired instruments beat against each other, the *ombak* sound)
  - Sundanese: angklung, calung, kacapi, suling
  - Other Nusantara instruments: talempong (Minangkabau), kolintang (Minahasa), sasando (Rote)

  All instruments are synthesised in the browser with the Web Audio API; no samples are loaded.
- **One 16:9 frame, scaled like a picture**: as in Nusantara Opera, the whole game is a fixed 1024 × 576 frame that is scaled to fit the window and centred, with the rest of the screen filled in the deck colour. Every screen, from a phone held sideways to a large monitor, shows exactly the same layout, only bigger or smaller. Every dialog opens in the middle of the frame at the Opera's sizes: catalogues (songs, ricikan, stages) and settings at 920 × 544 with the search box in the title row, *Rekaman* at 640 wide, and the small *Dijeda* card, which appears only when the device itself silenced the page while you were away. As in the Opera, a phone held upright first shows *Putar HP-mu* (with a *Tetap tegak saja* button to carry on anyway), the stage shows a *Nyalakan suara* button until the browser lets the sound play, and *Layar* turns a phone to landscape when it goes full screen.
- **Look and layout**: the interface follows the Nusantara Opera family: the Grandstander typeface, a centred title over the stage, rounded brown tool buttons in the top corners (*Rec*, *MIDI*, *Layar* on the left; *Panggung*, *Ricikan*, *Lagu* on the right), and a deck under the bars in warm soga brown (darker under the wayang stage, teak under the pendopo). In free play the deck is one row, as in the Opera: the strip of notes you strike on the left, and laras, gong accompaniment, tempo, the eye button that hides the controls (*Fokus*) and the gear button on the right; during a song it becomes the player row. The corner tools never move or disappear: while a song runs the bars draw in between the two columns, so no lane falls behind a button. Everything that opens (songs, ricikan, stage, settings, the recorded video) rises from the bottom as a cream sheet in light mode or a teal sheet in dark mode, with red pill buttons. The game fills the screen with no page scrolling.
- **Settings (gear)**: a sound mixer (main volume, accompaniment, player), theme (Otomatis, Terang, Gelap), keyboard letters on the bars, and hiding the controls automatically while a song plays.
- **Song catalogue**: laid out like the Opera's catalogues. The title row holds *Pilih lagu*, the search box and the close button; under it are category chips with song counts (Semua, Indonesia, Gending Jawa, Klasik, Dunia, and MIDI once you have opened a file) and the *Urutkan* button, which shows a dot when sorting (difficulty, A–Z or length) or the difficulty filter is changed. Songs are two columns of cards with three small difficulty dots and the length, grouped under Mudah, Sedang and Sulit. The tray at the bottom shows the selected song and the *Dengarkan*, *Latihan* and *Main* buttons; gamelan accompaniment and the guide melody open from the options button beside them.
- **Stage (Panggung)**: an all-night wayang kulit performance (*wayang semalam suntuk*) seen from among the musicians, in five settings picked from picture cards with the *Panggung* button. The dalang, the sinden, the audience and every nayaga with their gamelan stay the same in all five; only the place, the light and the sky change, each with its own light-theme and dark-theme look. The deck under the bars takes its colour from the setting.
  - *Pendopo Joglo* (default): a hall with carved gebyok walls and a joglo roof, lanterns, and the glowing kelir with the blencong lamp.
  - *Halaman Desa*: an open village yard under the stars (late afternoon in the light theme), with torches, strings of bulbs, penjor, woven bamboo mats, houses with lit windows, palms and volcanoes on the horizon, and fireflies.
  - *Bangsal Keraton*: a palace hall with red-and-gold pillars, arched doorways onto the courtyard, a marble floor with a royal carpet, and crystal chandeliers.
  - *Pesisir*: a plank stage on the beach, the full moon (or low sun) glittering on the sea, jukung boats with lamps, a fishing net, and palms along the shore.
  - *Malam Hujan*: under a striped tratag while rain pours outside, lamps mirrored in the wet ground, and lightning now and then in the dark theme.

  Every accompaniment part, kendang stroke and colotomic gong makes the matching nayaga strike the key or kettle that sounds; saron players damp the previous key; the gong and kempul swing and ripple; the dalang's puppets jump on kendang strokes. Your chosen ricikan sits in a spotlight, painted in its own material. The view pans gently with the mouse, sweeps across in *Dengarkan*, and is dimmed per mode so notes stay readable (Dengarkan 100%, Main bebas 90%, Latihan 55%, Main 40%). With reduced motion the camera, rain, twinkling and swinging stop.

## Songs

The built-in songs are public-domain or traditional melodies:

- Nusantara folk songs (lagu daerah)
- Indonesian national songs by W.R. Supratman (Ibu Kita Kartini, Di Timur Matahari), Cornel Simanjuntak (Maju Tak Gentar; he died in 1946, so his songs are public domain in Indonesia) and the 1868 hymn tune used for Ibu Pertiwi. Indonesia Raya is left out on purpose, because Law 24/2009 governs how the national anthem may be performed and adapted.
- 54 Javanese gending in their original laras (slendro or pelog), with gong, kenong, kempul and kethuk placed by form:
  - lancaran, bubaran, ladrang and ketawang, e.g. Ladrang Pangkur, Ladrang Moncèr, Ladrang Sri Widada, Ketawang Puspawarna, Ketawang Sukma Ilang, Bubaran Udan Mas
  - the fast wayang forms: sampak, srepegan and ayak-ayakan
  - *garap peking* versions, where you play the peking part: every balungan note twice, anticipating the beat
- Japanese school and children's songs from before 1930
- Irish and Scottish dance tunes
- Children's songs, holiday songs and world folk songs
- 73 classical pieces, sorted from easy to hard: Bach, Handel, Mozart, Haydn, Beethoven, Schubert, Schumann, Burgmüller, Czerny, Kuhlau, Tchaikovsky, Grieg, Brahms, Debussy, Satie, Joplin, Strauss, Sousa, Holst and others

A melody is included only when its composer and lyricist died before 1956 and it was published before 1931, or when it is a traditional song with no known composer. Where only the melody is public domain, the song has no lyrics.

Some Nusantara melodies were taken from the melody track of keyboard-arrangement MIDI files and their rhythm was quantised. These melodies may differ slightly from the versions taught in schools.

The balungan of most gending were transcribed from Appendix 2 (Javanese cipher notation) of *Karawitan: Source Readings in Javanese Gamelan and Vocal Music*, vol. 3, edited by Judith Becker (University of Michigan, 1988; open access through OAPEN), which collects notation from Javanese gending books. That notation gives the balungan in one octave, so the game places slendro pieces on a saron (low 6 up to high 1, choosing the octave with the smallest leap) and keeps pelog pieces within 1 to 7. Where a source gives no buka, the last two gatra of the gongan are used instead, and the song card says so.

Most classical melodies were extracted from the top voice of MIDI files from the [Mutopia Project](https://www.mutopiaproject.org/), whose editions are public domain or Creative Commons licensed. The game's bars are diatonic, so a piece is included only when almost all of its notes fit one major scale. In pieces with a few chromatic notes (at most about 6%), those notes are moved to the nearest bar below, and the song card mentions it when several notes were changed. A few notes far outside the bar range are moved by an octave.

## Deploying on Vercel

Import the repository and keep the default settings: Vercel serves `index.html` from the root as a static site.

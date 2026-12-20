# nusantaramusic — gamelan piano

nusantaramusic (formerly Tabuh; this repository keeps the old name) is a browser game where you play Indonesian gamelan instruments like a piano. Notes fall toward a gold line, Piano Tiles style, while a gamelan orchestra accompanies you.

The whole game is a single self-contained file, `index.html`. It needs no build step and no server code. The icon files next to it (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-512.png`) give the browser tab and home-screen shortcuts the nusantaramusic logo; the SVG icon is also inlined in the page, so the tab icon shows even if only `index.html` is copied.

## Playing

- Open `index.html` in a modern browser, or serve the folder with any static host (Vercel, GitHub Pages, Netlify).
- **Main bebas**: free play in diatonic, pelog or slendro tuning.
- **Song timeline**: during a song, the red line at the top of the stage is a scrubber. Drag it (or press ← / →, 5 seconds per press) to jump anywhere; the song continues from a little before that point, pause stays as it was. Notes you skipped over are not counted as misses, and a run that was moved is not saved as a record.
- **Video recording**: the record button (header, or the dock on phones) records the stage, the falling notes, the HUD and the bars together with the game's sound into an MP4 or WebM file, depending on the browser. When you stop, a preview opens with a download button.
- **Hide and full screen**: the eye button hides the header and controls so only the stage and the bars remain; the corner button switches to full screen. Where full screen is not allowed (some embedded frames, iPhone Safari) the game hides the controls instead. A setting can hide the controls automatically while a song plays.
- **Mainkan lagu**: pick a song, then choose
  - *Main*: hit each bar as it reaches the line
  - *Latihan*: the song waits for the right bar
  - *Dengarkan*: the orchestra plays it for you
- Keys: `A S D F G H J` (or `1`–`7`) play 1–7, `Q W E R T Y U` play the high octave, `B N M` play low 5, 6 and 7. Space pauses a song.
- **Impor MIDI**: load your own `.mid` file, choose the track to play, and the gamelan plays the other tracks.
- **Ricikan**: choose one of 25 instruments to play. The bars change material to match (bronze, kettle gongs, wood, bamboo or strings).
  - Javanese gamelan: saron, demung, peking, slenthem, gendèr, gendèr panerus, bonang, bonang panerus, kenong, kempul, gambang, siter, rebab
  - Balinese gamelan: gangsa, kantilan, reyong, rindik, jegog (paired instruments beat against each other, the *ombak* sound)
  - Sundanese: angklung, calung, kacapi, suling
  - Other Nusantara instruments: talempong (Minangkabau), kolintang (Minahasa), sasando (Rote)

  All instruments are synthesised in the browser with the Web Audio API; no samples are loaded.
- **Layout**: the game fills the screen with no page scrolling. The control dock keeps the ricikan picker, laras, gong accompaniment, tempo and volume in one row on wide screens; on phones and tablets the secondary controls move into a bottom sheet opened with *Atur*. The gear menu also holds a sound mixer (accompaniment and player volume, under the main volume), the stage, theme (Otomatis, Terang, Gelap) and keyboard-letter options.
- **Song picker**: five categories (Semua, Indonesia, Gending Jawa, Klasik, Dunia, plus MIDI once a file is imported), a difficulty filter (Mudah, Sedang, Sulit) and a sort order (by difficulty, or A–Z), in a side list (a scrolling row on phones), song settings and MIDI import in compact panels, and a sticky bar with the selected song and the *Main*, *Latihan* and *Dengarkan* buttons.
- **Stage (Panggung)**: two backdrops, picked in the settings menu.
  - *Wayang* (default): an all-night wayang kulit performance seen from among the musicians. A hall with carved gebyok walls and a joglo roof, the glowing kelir with the blencong lamp, the dalang moving two puppets, pesinden, and an audience sitting on both sides. The gamelan sits in a loose horseshoe, so players face different ways instead of one row facing the front. Every accompaniment part, kendang stroke and colotomic gong makes the matching nayaga strike the key or kettle that sounds; saron players damp the previous key; the gong and kempul swing and ripple; the dalang's puppets jump on kendang strokes. Your chosen ricikan sits in a spotlight, painted in its own material. The view pans gently with the mouse, sweeps across the hall in *Dengarkan*, and is dimmed per mode so notes stay readable (Dengarkan 100%, Main bebas 90%, Latihan 55%, Main 40%). With reduced motion the camera and swinging stop and only the glows remain.
  - *Sederhana*: the earlier lightweight ensemble in a pendopo, for slower devices.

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

# Tabuh — gamelan piano

Tabuh is a browser game where you play Indonesian gamelan bars (saron, gendèr, bonang, gambang) like a piano. Notes fall toward a gold line, Piano Tiles style, while a gamelan orchestra accompanies you.

The whole game is a single self-contained file, `index.html`. It needs no build step and no server code.

## Playing

- Open `index.html` in a modern browser, or serve the folder with any static host (Vercel, GitHub Pages, Netlify).
- **Main bebas**: free play in diatonic, pelog or slendro tuning.
- **Mainkan lagu**: pick a song, then choose
  - *Main*: hit each bar as it reaches the line
  - *Latihan*: the song waits for the right bar
  - *Dengarkan*: the orchestra plays it for you
- Keys: `A S D F G H J` (or `1`–`7`) play 1–7, `Q W E R T Y U` play the high octave, `B N M` play low 5, 6 and 7. Space pauses a song.
- **Impor MIDI**: load your own `.mid` file, choose the track to play, and the gamelan plays the other tracks.

## Songs

The built-in songs are public-domain or traditional melodies:

- Nusantara folk songs (lagu daerah)
- Indonesian national songs by W.R. Supratman (Ibu Kita Kartini, Di Timur Matahari) and the 1868 hymn tune used for Ibu Pertiwi. Indonesia Raya is left out on purpose, because Law 24/2009 governs how the national anthem may be performed and adapted.
- Javanese gending in their original laras
- Japanese school and children's songs from before 1930
- Irish and Scottish dance tunes
- Children's songs, holiday songs, world folk songs and classical themes

A melody is included only when its composer and lyricist died before 1956 and it was published before 1931, or when it is a traditional song with no known composer. Where only the melody is public domain, the song has no lyrics.

Some Nusantara melodies were taken from the melody track of keyboard-arrangement MIDI files and their rhythm was quantised. These melodies may differ slightly from the versions taught in schools.

## Deploying on Vercel

Import the repository and keep the default settings: Vercel serves `index.html` from the root as a static site.

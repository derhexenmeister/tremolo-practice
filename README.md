# Tremolo harmonica tools

Free, offline-capable pages for people learning and looking after
tremolo harmonicas, mainly Asian-tuned ones (21 or 24 holes). Octave
harmonicas that use the same note layout, such as Kongsheng's, work
too.

Open `index.html` for a menu of everything here.

## What's in it

- `index.html`: the menu page.
- `tremolo_practice.html` (version 1.31, December 30, 2026): a
  practice page that listens through the microphone and follows you
  note by note. It includes:
  - a tuner;
  - tunes and songs;
  - graded exercises, with a harmonica diagram that shows the holes
    to play;
  - a demo player, a metronome and a play-along mode.

  Notation can be shown in the harmonica's own key or transposed to
  C.
- `tremolotuner.html` (version 1.2, January 1, 2027): a tuning aid.
  It measures both reeds of every hole, including the beat between
  them, from live playing or from a recording. It compares the result
  with a chosen amount of tremolo ("wetness") and graphs beat rate
  against hole. A Quick check tab confirms your harmonica's layout,
  key and octave first, and clicking a hole plays its target tone.
  **Experimental:** it was made to give a feel for how wet or dry a
  tremolo is tuned, and has not yet been used to tune a harmonica.
- `tremolo_hymnal.pdf` (version 2.1, January 1, 2027): 53 hymns and
  15 Christmas tunes. Each has a tremolo player's tab with the melody
  in notation, guitar chords, words and jianpu. The tabs are the
  player's own work; we only reformatted them into this book.

## Using the pages

- Each page is a single self-contained HTML file with no outside
  downloads. You can save any of them to your computer and open them
  without an internet connection.
- The practice page and the tuner need microphone permission. Use a
  quiet room and a built-in or wired microphone, because Bluetooth
  headsets process the sound.
- On the practice page, start with the tuner tab to check that each
  hole is recognized. Set the octave offset if it isn't.
- The pages were tested on macOS with Safari and Chrome. Other
  browsers may work but haven't been tested.
- The tuner has been tested only with simulated harmonicas so far.
  Treat its numbers as a guide, and check important ones against a
  good strobe tuner. Its default reference is A = 443 Hz, the usual
  pitch for Asian tremolos; presets for 440, 442 and 445 are next to
  it.

## Publishing on GitHub Pages

1. Put all five files at the top level of the repository.
2. In the repository's Settings, open Pages and choose to deploy from
   the branch, using the root folder.
3. The site is then at `https://<user>.github.io/<repository>/`, with
   `index.html` as its front page.

## How this was made, and reuse

These pages were produced with AI tools (Claude, made by Anthropic).
The AI did the grunt work: programming, formatting and transcription.
It isn't meant to replace the artistry of human teachers and
performers. The demo playback is deliberately plain. Listen to
experienced players on every instrument to learn the music itself.

- **The two HTML pages** are free to use, copy and change as you see
  fit.
- **The hymnal** is free to download, print and share for personal,
  church and teaching use. It is not for sale: it may not be sold, or
  included in anything that is sold. Songs still in copyright say so
  on their pages, and their rights stay with their owners.

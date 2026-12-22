# text player

text player is a player for texts.

## features

text player consists of functional fake interfaces or simulators of common communication platforms that work offline.

### reader

you can load any text to play it like it's someone's messages in telegram and discord or as video subtitles (without the image).

texts can be converted to chat style and fragmented by various options, including even typos for chat style. you can click through pieces or set up the speed for autoplay mode.

### roleplay

you can send messages in the chat interface and export them. in telegram, you can highlight received messages by putting likes on them to export later.

in tg and dc, you can customize personas and change who you write as. in telegram there are two personas and in discord many.

### notebook

in telegram, you can create channels, not only chats. people widely use private messages on real platforms as personal notes.

TP works offline with a local server; tg channels and dc channels are stored as human-readable text files.

## install

to run TP, download all files and run server/server.py.

## status

TP is made as a home project with zero coding. the online demo is not fully functional. i can fix bugs sometimes, but if it basically works for my needs, i don't have reasons to test, update and develop the app now. i mainly use tg and subs for reading, storing not more than one or two texts at a time, also notes in tg.

alternatives are various ADHD and speedreading readers and addons. i think this app helps with cultural anxiety and communicational detachment, but it's important to see it as a scaffolding and avoid using it from the point of achievement and bruteforce, which it tries to resist in its concept. people can play with texts, such as texts' form and appearance or interaction options, in various ways, using basic apps and not excessively technological methods, to feel more familiar, comfortable and in control with them. there are still more layers and contexts than just "reading a text".

## code

TP can be divided in several parts. 1) interface simulators 2) chatify converter 3) batch importer

### import

you can batch import texts with readings.py (convert to .txt) and import.py (add to the app). dc, tg, and subs all have folders for organizing.

### chat style converter

chatify is an independent cli tool that converts plain text to chat style by various operators shown in the help message below.

```
usage: py chatify/cli.py <path> --chat "pdf low punct sep blank"

ops
  pdf         reassemble PDF-wrapped lines
  low         lowercase
  punct       split on punctuation
  rem         remove punctuation
  lines       split on newlines
  line        collapse to one line
  sent        split on sentence endings
  chunk N     split into blocks of N words
  short       shorthand (en, ru)
  typo N      insert typos, N = drunkness 0|2|..|10
  sep X       blank | newline | none (default none)
```

example: "pdf low rem": turn the torn pdf copypaste to a whole text in lowercase and with no punctuation.

shorthand converters are bref for EN (https://github.com/i0Z3R0/Bref-Shorthand-Converter) and scrpcht for RU (bunetj). bref is a large dictionary with plain text and skrpcht a little dic with plain text and regex plus some automatic rules.

optional installation to use from anywhere:

```
cd chatify
pip install -e .
```


# text player

text player plays texts.

simulators are: telegram, discord; video player for subtitles; led scroller.

you can read texts like it's messanger or subtitles; keep notes by writing into chat; roleplay with prepared scripts and chat to yourself.

## outline

1) usage
2) inside
3) about

## features

usages:

1) reader. control the speed or trigger manually, enjoy the simulator

2) roleplay. names, colors, smooth experience

3) notes. chat - export to clipboard; telegram channel, discord channel - storage in local files

it works locally, offline. a demo is rather for how it looks: https://bunetj.github.io/text-player/

you download the files and run the server.

## components

▶ interface simulators

💬 chatify converter

📁 texts library

## importing texts

- ui
- readings.py (convert to .txt), import.py (add to the app) - for multiple local files

## chatify

chatify is an independent cli tool that converts plain text to chat style as shown in the help message below.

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

eg "pdf low rem": change a torn pdf copypaste to a whole one in lowercase with no punct.

shorthand converters are bref for EN (https://github.com/i0Z3R0/Bref-Shorthand-Converter) and skrpcht for RU (bunetj). bref is a large dictionary with plain text and skrpcht a little dic with plain text and regex plus some automatic rules.

optional installation to use from anywhere:

```
cd chatify
pip install -e .
```

## development, context

status: frozen

TP is an isolated home project made with zero coding.


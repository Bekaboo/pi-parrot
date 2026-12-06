<h1 align='center'>
  pi-parrot
</h1>

<p align='center'>
  <img src="assets/pi-parrot.png" width="256" alt="pi-parrot">
</p>

<p align='center'>
  <b>Pirrot the parrot, in your Pi agent</b>
</p>

*Pirrot* is a parrot (more accurately, a masaw) that lives inside your Pi agent
that likes to sing and flap its wings.

## Features

This extension makes the default Pi logo gradually recompose to a lovely parrot
when an empty session opens, then flies back into the logo once the session
holds its first message.

Demo:

<p align='center'>
  <img src="assets/session-demo.gif" width="880" alt="A pi session recorded end to end: the Pi logo recomposes into the parrot, the parrot sings, a message is typed and sent, and the parrot flies home into the logo">
</p>

Animations include:

| Animation     | Demo                                                              | When                                                      |
|---------------|-------------------------------------------------------------------|-----------------------------------------------------------|
| Recompose in  | <img src="assets/recompose-in.gif" width="72" alt="compose-in">   | After the logo holds for 2 s, when an empty session opens |
| Recompose out | <img src="assets/recompose-out.gif" width="72" alt="compose-out"> | When the session holds its first message                  |
| Flap          | <img src="assets/flap.gif" width="72" alt="flap">                 | While the greeting loops                                  |
| Nod           | <img src="assets/nod.gif" width="72" alt="nod">                   | While the greeting loops                                  |
| Look around   | <img src="assets/look-around.gif" width="72" alt="look-around">   | While the greeting loops                                  |
| Sing          | <img src="assets/sing.gif" width="192" alt="sing">                | While the greeting loops                                  |

Each session picks one of the four loop motions at random, so greetings
differ. The two recompose animations frame it on every run.

## Installation

```bash
pi install npm:pi-parrot
```

To try it without adding it to your settings:

```bash
pi -e npm:pi-parrot
```

## Requirements

- Pi >= 1.5.0
- Terminal that reports its color mode. The bird is drawn
with the brand palette, adaptively degraded for 256-color and monochrome
terminals.

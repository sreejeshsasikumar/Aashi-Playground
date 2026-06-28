# Aashi Playground

A bright, friendly games arcade made for kids — five simple games in one self-contained `index.html`. No ads, no tracking, works offline.

## Games

- 🫧 **Flappy Pip** — tap to fly Pip gently through the gaps
- 👾 **Crew Dash** — an Among Us–style chase: collect the ✓ tasks and dodge the impostor
- 🧺 **Fruit Catch** — move the basket to catch falling fruit (3 lives)
- 🎈 **Bubble Pop** — pop the bubbles before they float away (3 lives)
- 🧠 **Memory Match** — flip the cards and find the matching pairs

## Features

- **Fully self-contained** — no CDNs, web fonts, or image files. Every graphic is drawn with SVG/Canvas/emoji, so it renders perfectly **offline** and when opened directly on a phone or tablet.
- **Touch, mouse and keyboard** controls; big kid-friendly tap targets.
- **"Make bigger" / fullscreen** button on every game (native fullscreen where supported, CSS fill on iOS).
- **Sound** via WebAudio with a mute toggle; **best scores** saved locally; confetti on a new best.
- Gentle, slowed-down difficulty tuned for young players.
- Respects `prefers-reduced-motion`.

## Run locally

It's a single static file — open `index.html`, or serve it:

```bash
python3 -m http.server 8770
# then open http://localhost:8770/index.html
```

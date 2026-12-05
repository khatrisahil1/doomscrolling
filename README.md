# Doomscroll Callout

A web page that watches your webcam while you work and calls you out when it sees a phone in your hand.

- Phone detection runs fully in your browser (TensorFlow.js + COCO-SSD). Video never leaves your computer.
- Add your own callout audio clips on the page; they're saved in your browser only.
- Optionally list clips placed in `clips/` inside `clips/manifest.json` (e.g. `{"clips": ["lock-in.mp3"]}`) to make them built in. Only add audio you have the rights to share.

Open the hosted page, press **Start**, allow camera access, and stay locked in.

# Doorbell sim

A single-page web app with one big doorbell button. Upload a doorbell sound and the app splits it into two parts: the **ding** plays when you press the button, the **dong** plays when you release it.

- The split is detected automatically at the start of the second chime, and you can drag it on the waveform or use the slider.
- Works with mouse, touch, and keyboard (hold Space or Enter on the button).
- A built-in sample chime is loaded so the button works right away. Upload your own sound from the button in the top right.
- Audio is processed in the browser with the Web Audio API; nothing is uploaded to a server.

Hosted on GitHub Pages from the `main` branch root.

## Install on your phone

The app is a PWA. Open it on GitHub Pages, then:
- **iPhone (Safari):** Share → Add to Home Screen.
- **Android (Chrome):** menu → Install app.

It works offline once installed, and it remembers your uploaded sound and split settings on that device.

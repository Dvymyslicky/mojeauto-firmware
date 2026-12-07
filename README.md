# MojeAuto – firmvér

Aktualizácie pre jednotku v aute (ESP32-C3) a okrúhly displej MojeAuto.

Nič odtiaľto netreba sťahovať ručne. Appka MojeAuto si nové verzie podľa `manifest.json` stiahne sama, overí kontrolný súčet SHA-256 a cez Bluetooth ich nahrá do zariadenia (Stav → Aktualizácie).

- `manifest.json` – aktuálne verzie, odkazy a kontrolné súčty
- `c3-<verzia>.bin` – jednotka v aute
- `display-<verzia>.bin` – displej

# PS5 Payload Hub by Shadow (DukV)

A single-file payload sender and manager for PS5, in Arabic and English.

> **Beta:** tested against a simulated console only, not yet on real PS5 hardware.

## Features
- Saved payloads vault (IndexedDB) and quick send for `.bin` / `.elf`
- IP and port saved automatically (ports 9020 / 9021)
- Progress bar and status messages

## How to use
1. Download `index.html` and open it in your browser.
2. **Standard ELF Loader / BinLoader:** click **Download ps5_bridge.py**, put it next to `index.html`, run `python ps5_bridge.py`, then open `http://localhost:8787`. Requires Python 3.
3. **Loaders that accept HTTP POST:** use Direct mode. Do not use it with a raw BinLoader, as it may crash the console.
4. Enter your PS5 IP address, pick a payload and press **Send**.

Your computer and PS5 must be on the same local network.

## طريقة الاستخدام
1. نزّل `index.html` وافتحه في المتصفح.
2. **مع ELF Loader أو BinLoader العادي:** نزّل `ps5_bridge.py` من الزر، وضعه بجانب `index.html`، وشغّل `python ps5_bridge.py` ثم افتح `http://localhost:8787`.
3. **الوضع المباشر:** فقط للمحمّلات التي تقبل HTTP POST.
4. أدخل عنوان IP للجهاز، واختر البيلود، واضغط **إرسال**.

---
© 2026 Shadow (DukV). All rights reserved. · https://github.com/DukV

# GreenFlow 🚦

Prototype **lampu lalu lintas adaptif** yang menggabungkan computer vision, perangkat ESP32, dan logika pengaturan fase lampu.

## Isi repository

- `Final Code/app.py` — server/prototipe utama.
- `Final Code/inference.py` — inferensi model visi komputer.
- `Final Code/traffic_logic.py` — logika status dan fase lampu.
- `Final Code/ESP32-CAM.ino` — firmware kamera.
- `Final Code/ESP32C6.ino` — firmware kontroler lampu.
- `Hardware & Software/model.json` — metadata model/perangkat.

## Alur sistem

```text
Kamera ESP32 ──► server + model deteksi ──► logika traffic ──► ESP32 lampu
``` 

## Menjalankan

```bash
git clone https://github.com/gathanega/GreenFlow.git
cd GreenFlow/Final Code
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Detail deployment ada di `Final Code/DEPLOY_VPS.md`.

> **Keselamatan:** prototype/riset ini bukan perangkat pengendali lalu lintas tersertifikasi. Jangan sambungkan ke lampu lalu lintas publik tanpa validasi fail-safe, izin, dan pengawasan teknis.

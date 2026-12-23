# RoadGuard: Smart Road Safety System (v12)

RoadGuard detects potholes, cracks and damaged road surfaces from photos or a live camera. It gives beep and voice warnings, maps hazards by GPS, exports data and prepares complaints for authorities. It has a dark navy and turquoise interface, runs on mobile and desktop, and needs no server.

## Features

### Detection and warnings
- **Scan Road:** take a photo or select several from the gallery. Results show damage type (pothole, crack, other), confidence and severity. Each scan is kept separate.
- **Live Monitoring:** checks the road through the rear camera. An alarm needs damage in at least 2 of 3 frames, which reduces false alarms. A clear road is announced as "Plain road, keep going" about every 10 seconds.
- **Alarms:** the beep and full voice sentence repeat until you press **STOP ALARM**. In live mode, the alarm also stops when the road clears. After STOP, new alarms are muted for 10 seconds. Live mode shows a flashing STOP banner.
- **Voice messages:** these match what was found (potholes, cracks, both or other damage). A separate "under water" warning is used only when deep water fully covers a pothole.
- **Water-filled potholes:** the banner and an English + Hindi voice warning ask you to slow down.
- **Rain mode:** sensitivity +15, minimum confidence -5, and a "drive slowly" reminder. It may cause more false alarms.
- Warnings can be turned off with the bell button or in Settings.

### Location, insights and reporting
- **GPS:** live and camera scans are tagged with location, and live mode shows GPS status. Location is stored only on the phone unless you share or export it.
- **Photo location:** gallery photos use their EXIF GPS. Without it, your current position is used (can be disabled). WhatsApp removes GPS data, so send photos as a Document or copy them by cable.
- **Insights:** scan counts, damage types, severity, a 7-day chart, an offline damage map and risk-ranked hotspots.
- **Export:** CSV, GeoJSON (QGIS, Google My Maps, geojson.io) and a printable PDF Road Condition Report.
- **Report to authority:** creates a Hindi + English complaint with photo, map link, time, damage type and severity. Available from damage results, history, the live screen (last hazard) and top hotspots.
  - Send by Share, WhatsApp or Email, or use Copy, Save photo or Print/PDF. The Nagar Nigam/PWD contact is saved on the device.
  - WhatsApp and email links do not attach photos. Use **Share**, or save and attach the photo.
  - Check the site yourself before sending a report.
- **History:** date, time, type, confidence and location link. Delete single results or clear everything.

## Setup

**Computer**
1. Extract the zip.
2. In that folder, run `python -m http.server 8000`.
3. Open http://localhost:8000.

Opening `index.html` directly supports photo scans, but live camera and app installation need localhost or HTTPS.

**Android**
1. Upload the folder to Netlify Drop or GitHub Pages (both free, with HTTPS).
2. Open the link in Chrome.
3. Choose **Add to Home screen** or **Install app**. It then works offline.

## Detection Engine

The default engine (`detector.js`) is rule-based JavaScript image analysis, **not a trained deep-learning model**. It compares brightness, shape and texture against the surrounding road to find cracks, potholes and other damage.

**Limitations**
- Shadows, tyre marks, oil stains and patchwork may be flagged as damage.
- Faint cracks or damage on wet roads may be missed.
- "Other damage" is the least reliable class. Vehicles, trees or buildings can trigger it.
- Water-filled potholes and all road types cannot be guaranteed without a trained model.

For best results, use clear photos taken facing the road, and adjust *Sensitivity* and *Minimum confidence* in Settings.

### Optional trained model
Upload a YOLOv8 `.onnx` model in **Settings > Trained AI model**, or place it at `models/road-damage.onnx`. The rules engine remains the fallback. An uploaded model is remembered on the device. The first use needs internet unless the ONNX runtime is in `lib/`.

See `docs/MODEL_GUIDE.md` and `docs/train_road_damage_yolov8.ipynb` (Colab).

## Evaluation for Research Papers
1. Collect 50–100 road photos and create YOLO `.txt` labels with LabelImg or Roboflow.
2. Open `evaluate.html`, select the images and labels, and run it. It reports Precision, Recall, F1 and speed, and can export predicted labels to speed up labelling.
3. Copy the Markdown table into Table I of your paper.
4. Train a model in Colab, run the evaluation again and compare both results.

## Files

| File or folder | Purpose |
|---|---|
| `index.html`, `style.css` | Structure and design |
| `app.js` | Scan, live mode, warnings, history, settings |
| `detector.js`, `model.js` | Rules engine and optional ONNX engine |
| `geo.js`, `exif.js` | GPS and photo location |
| `insights.js`, `report.js` | Insights, exports and authority reports |
| `evaluate.html`, `evaluate.js` | Accuracy evaluation |
| `docs/`, `models/`, `lib/` | Guides, model and offline runtime |
| `manifest.json`, `sw.js`, `icons/` | Installable offline app (PWA) |

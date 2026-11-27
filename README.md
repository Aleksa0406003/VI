# 🐝 Queen Bee Detector

On-device computer vision app that detects the queen bee in a hive frame using a YOLOv8 model running locally on the phone — no server, no cloud, no internet required.

<div align="center">
  <img src="screenshots/app-detection-1.png" width="30%" alt="Detection 1" />
  <img src="screenshots/app-detection-2.png" width="30%" alt="Detection 2" />
  <img src="screenshots/app-detection-3.png" width="30%" alt="Detection 3" />
</div><!-- Add a GIF or screenshot here. This is the single most important thing in the README. -->
![Demo](screenshots/demo.gif)

## Why

Beekeepers inspect frames manually to find the queen — a slow and error-prone task that often stresses the colony. This app automates that first step: point the camera at a frame and get the queen highlighted in real time, fully offline.

## App Interface

The app is fully localized (Serbian/Bosnian) and designed for field use. It handles both the initial empty state and successful detections, providing not just the bounding box and confidence score, but also a text-based description of the queen's location on the frame (e.g., "Center", "Left Side, Middle Height") for easier manual verification.

| Initial State | Successful Detection |
| :---: | :---: |
| <img src="screenshots/app-empty.png" width="400" alt="Empty State" /> | <img src="screenshots/app-detection-3.png" width="400" alt="Centered Detection" /> |

## How it works

```
Camera / gallery image
    │
    ▼
Preprocessing (resize to 640×640, RGB→float32, NCHW)   src/ml/preprocess.js
    │
    ▼
YOLOv8n inference (TFLite, on-device)                  src/ml/loadModel.js
    │
    ▼
YOLO postprocessing                                    src/ml/yoloPostprocess.js
  - confidence threshold 0.4
  - IoU threshold 0.45 + non-max suppression
  - class mapping ("queen bee")
    │
    ▼
Bounding box + confidence % + location label rendered on screen
```

The model runs fully on-device via [`react-native-fast-tflite`](https://github.com/mrousavy/react-native-fast-tflite) using the JSI interface, so there is no network call, no backend latency, and no privacy concern.

## Tech stack

- **App**: React Native (JavaScript / TypeScript)
- **On-device inference**: `react-native-fast-tflite` (JSI, float32 model)
- **Image preprocessing**: `@shopify/react-native-skia` (GPU-accelerated resize + pixel readback)
- **Camera / gallery**: `react-native-image-picker`
- **Bounding box rendering**: `react-native-svg`
- **Model**: YOLOv8n trained with Ultralytics, exported to TFLite

## Model

- **Architecture**: YOLOv8n (nano), transfer-learned from COCO weights
- **Input size**: 640×640
- **Input tensor**: `[1, 3, 640, 640]`, NCHW, pixels normalized to `[0, 1]`
- **Classes**: 1 (`queen_bee`)
- **Dataset**: 1,350 labeled hive-frame images from [Roboflow Universe — "queen bee detection" v2](https://universe.roboflow.com/), CC BY 4.0, annotated in YOLOv8 format
- **Split**: 1,173 train / 118 validation / 59 test
- **Training**: Ultralytics YOLOv8, 100 epochs, batch size 8, lr₀ = 0.01, momentum 0.937, weight decay 0.0005, warm-up 3 epochs, with default augmentations (HSV jitter, translate/scale, horizontal flip p=0.5, mosaic, random erasing, RandAugment)
- **Export**: `.pt` → TFLite float32 via Google Colab (int8 variant also exported, not used in the app)

### Results

Evaluated on the **validation set** (118 images) at epoch 100:

| Metric    | Value   |
|-----------|---------|
| Precision | 99.08 % |
| Recall    | 98.31 % |
| mAP@0.50  | 99.30 % |
| mAP@0.50–0.95 | 87.62 % |

Training curves and the normalized confusion matrix (shown in the project report) confirm stable convergence with no overfitting — train and validation losses drop in parallel, and background false positives are negligible (0.01).

> Note: metrics above are on the held-out **validation** split. The 59-image **test** split was reserved for final sanity checks and was not used to tune the model.

## Getting started

```bash
# install dependencies
npm install

# run on Android
npm run android

# run on iOS
cd ios && pod install && cd ..
npm run ios
```

The `.tflite` model is bundled in `android/app/src/main/assets/` (and the iOS equivalent) and loaded at app startup while the splash screen is shown.

## Project structure

```
src/
  ml/
    loadModel.js       # loads the TFLite model via react-native-fast-tflite
    preprocess.js      # image → NCHW float32 tensor [1, 3, 640, 640]
    yoloPostprocess.js # raw [1, 5, 8400] output → boxes (conf 0.4, IoU 0.45, NMS)
App.tsx                # UI, camera/gallery, SVG overlay
android/, ios/         # native shells
```

## Implementation notes

- **NCHW layout**: the preprocessing step explicitly writes three separate planes (all R, then all G, then all B) into the input `Float32Array`, since the model expects channels-first — not interleaved RGB.
- **Normalized coordinates**: the exported TFLite graph already returns box coordinates normalized to `[0, 1]`, so postprocessing multiplies directly by the original image width/height (no intermediate scaling by the 640×640 input size).
- **Postprocessing pipeline**: read the `[1, 5, 8400]` output, filter by confidence ≥ 0.4, then apply NMS with IoU threshold 0.45, keeping the highest-scoring box per real queen.

## Limitations & next steps

- Dataset is relatively small (1,350 images) and drawn from a limited set of lighting and frame conditions; more varied field data is needed.
- Queen detection can degrade under occlusion, motion blur, or poor lighting.
- Next: on-device tracking across video frames, multi-queen support, and a larger annotated dataset collected from real apiaries.

## License

MIT — see [LICENSE](LICENSE). The training dataset is used under CC BY 4.0 (Roboflow Universe).

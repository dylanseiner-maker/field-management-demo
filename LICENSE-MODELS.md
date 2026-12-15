# Third-party model licenses

Field Management downloads the on-device plant model and its browser runtime the first time photo identification is used. Those files are not stored in this git repository.

## Google AIY plants_V1 vision classifier (TFLite v3)

- Variation page (license and file): https://www.kaggle.com/models/google/aiy/tfLite/vision-classifier-plants-v1/3
- SavedModel page: https://www.kaggle.com/models/google/aiy/tensorFlow1/vision-classifier-plants-v1/1
- Stable download: https://tfhub.dev/google/lite-model/aiy/vision/classifier/plants_V1/3?lite-format=tflite
- Official label map: https://www.gstatic.com/aihub/tfhub/labelmaps/aiy_plants_V1_labelmap.csv
- License: Apache License 2.0
- Size: 5,056,146 bytes (5.06 MB)
- Copyright: Google LLC

The scientific names in `src/lib/data/aiy-plants-v1-labels.ts` come from the official label map so identification can work offline after the TFLite file is cached.

This model is intended for plant species classification of a well-cropped photo. It is not a source for edibility, toxicity, or medical advice, and it is not a substitute for confirming the plant and following the herbicide label.

## LiteRT.js (`@litertjs/core`)

- Package: https://www.npmjs.com/package/@litertjs/core
- License: Apache License 2.0
- Copyright: Google LLC

The WASM runtime is copied from the npm package into `public/litert-wasm/` at build time and then cached on the device in the `field-management-models` Cache Storage entry. It is not committed to git.


## Midwest weeds specialist (`midwest-weeds-v1`)

- File: `public/models/midwest-weeds-v1.tflite` (1,957,800 bytes, float16 TFLite)
- Architecture: MobileNetV3-Small transfer learning, 10 classes, 224×224 uint8 input
- License of the trained weights: Apache License 2.0
- Model card: [MODEL-CARD.md](MODEL-CARD.md)
- Training-image attribution: [DATA-LICENSES.md](DATA-LICENSES.md)
- Training script: `scripts/weed-model/`

The weights were trained on CC0, CC-BY, and CC-BY-SA research-grade iNaturalist
photos (and a small Wikimedia Commons supplement for waterhemp). Those photos
are not redistributed in this repository.

# Model card: midwest-weeds-v1

A 10-class Midwest weed photo classifier used by Field Management as the
on-device specialist, alongside Google's AIY plants_V1 model.

## Intended use

Identify common South Dakota / Midwest field weeds from a well-cropped photo
taken in the field, entirely in the browser, with no account. This model is a
decision-support aid. It is not a spray diagnosis. Confirm the plant and follow
the product label.

## Architecture

- MobileNetV3-Small backbone, ImageNet-pretrained, transfer-learned in TensorFlow
  2.21 / Keras 3.15 on CPU
- Input: `uint8` RGB `[1, 224, 224, 3]`, center-cropped then resized (same
  preprocess as AIY plants_V1)
- Output: `float32` softmax over 10 classes
- Export: TensorFlow Lite float16, 1,957,800 bytes (1.96 MB)
- Runtime in the app: `@litertjs/core` (already used for plants_V1)

Classes: waterhemp (*Amaranthus tuberculatus*), kochia (*Bassia scoparia*),
foxtails (*Setaria viridis*, *S. pumila*, and *S. faberi* grouped), Palmer
amaranth (*A. palmeri*), redroot pigweed (*A. retroflexus*), common
lambsquarters, giant ragweed, Canada thistle, horseweed / marestail, and
“other plant / not a target weed” (corn, soybean, alfalfa, wheat, common
ragweed, dandelion).

The three foxtail species were grouped because a 12-class run mainly confused
them with each other; the grouped foxtail class is much more reliable and
matches the Field Management weed guide.

## Training data

3,483 photos from research-grade iNaturalist observations (public API, no
account) plus a 35-image Wikimedia Commons supplement used only for waterhemp,
which has few openly licensed research-grade photos. Only CC0, CC-BY, and
CC-BY-SA photos were kept (2,530 CC-BY, 865 CC0, 88 CC-BY-SA). CC-BY-NC and
CC-BY-ND were excluded. Splits are grouped by observation so the same plant
does not appear in both train and test (70 / 15 / 15). See
[DATA-LICENSES.md](DATA-LICENSES.md) for photo-level attribution.

Waterhemp is the scarcest class: 183 images from 78 observations (148 iNaturalist,
35 Wikimedia Commons). Other classes were capped at 300 images.

Trained on an 8-core CPU (no GPU) with a frozen-backbone stage and a short
fine-tune of the last layers. Class weights were used because waterhemp is
smaller and the grouped foxtail class is larger.

## Held-out test results

On the observation-grouped test split (n = 521): **accuracy 59.3%, macro-F1
0.545**.

| Class | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| waterhemp | 0.33 | 0.44 | 0.38 | 32 |
| kochia | 0.37 | 0.41 | 0.39 | 32 |
| foxtails | 0.84 | 0.83 | 0.83 | 115 |
| Palmer amaranth | 0.46 | 0.43 | 0.44 | 51 |
| redroot pigweed | 0.62 | 0.52 | 0.56 | 64 |
| lambsquarters | 0.62 | 0.73 | 0.67 | 56 |
| giant ragweed | 0.59 | 0.59 | 0.59 | 39 |
| Canada thistle | 0.58 | 0.55 | 0.56 | 40 |
| horseweed | 0.49 | 0.63 | 0.55 | 43 |
| other | 0.59 | 0.39 | 0.47 | 49 |

Confusion highlights: waterhemp is often mixed with redroot pigweed, kochia, and
horseweed (14 of 32 correct; 3 to redroot, 1 to Palmer). Foxtails are fairly
well separated from the crop / “other” class (95 of 115 correct; 6 of 49 “other”
images were called foxtails). Kochia remains difficult.

A 12-class run that tried to name green, yellow, and giant foxtail separately
reached only 45.7% test accuracy, mostly because those three species were
confused with each other. Grouping them is the model that ships.

## Fresh photos not used in training

On seven Wikimedia Commons field photos held out by filename from training:
**6/7 top-1**. Strong hits included waterhemp 99%, green foxtail 99%,
lambsquarters 96%, Canada thistle 94%, and giant ragweed 61%. Kochia was a
correct but very low-confidence 26% (nearly tied with horseweed and Palmer).
Marestail was wrong (Palmer amaranth 53%).

On seven iNaturalist default-taxon photos also not in the training set:
**5/7 top-1**. Foxtail 99.5% and horseweed 98% were strong; waterhemp was
called redroot pigweed at 79%, and kochia was called waterhemp at 53% (true
kochia was second at 44%).

## How the app uses this model

The specialist runs alongside AIY plants_V1 on the same cropped photo. The app
prefers this model for foxtails, waterhemp, kochia, and the pigweed lookalikes
when it is reasonably confident, and leans on AIY for broader species coverage
or when this model says “other” or is unsure. Low-confidence results are still
shown with a warning. Confirm the plant before spraying.

## Limitations

- CPU training, a small backbone, and a modest (especially waterhemp) data set
  limit accuracy. Pigweeds are hard even for people.
- Research-grade iNaturalist photos are still a mix of close-ups, whole plants,
  and flowers, and they are not all Midwestern crop-field contexts.
- Seedlings, mixed weeds, blurry photos, and unusual lighting will fail more
  often.
- “Other” does not cover every non-target plant; unknown plants may be forced
  into a weed class at low confidence.
- Not for edibility, toxicity, or medical use. The herbicide label is the law.

## License of the weights

The trained TFLite weights are released under the Apache License 2.0. They were
trained on CC0, CC-BY, and CC-BY-SA photographs. Those photographs are not
distributed with the app; attribution is in DATA-LICENSES.md. MobileNetV3
ImageNet weights and TensorFlow / LiteRT.js are also Apache 2.0 (Google).

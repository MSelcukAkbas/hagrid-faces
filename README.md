# HaGRID Faces: Glasses & Hand-on-Face

**663,149 selfie face crops from 54,526 people, with two simple labels:** is the person wearing glasses, and is a hand on or in front of the face?

**[Get the dataset on Kaggle](https://www.kaggle.com/datasets/mselcukakbas/hagrid-faces-glasses-hand-on-face)**.

![48 example crops: glasses, hand on face, neither](assets/preview.jpg)

## Why this dataset

Many face datasets are built from celebrity photos. These are ordinary webcam and phone selfies, with real rooms, real lighting and real hands covering faces.

- **Simple:** one CSV, two yes/no labels
- **Ready to train:** train / val / test split, and no person appears in two splits
- **Two sizes in one:** use all 663,149 faces, or the balanced subset of 203,770

## How it was made

I started from more than a million gesture photos and turned them into a clean, ready-to-train face dataset.

| Step | Images |
|---|---:|
| Source photos scanned | 1,086,167 |
| Clear, large enough faces found and cropped | 738,359 |
| Final set, after removing junk, multi-face and uncertain images | **663,149** |
| Balanced subset for quick training | **203,770** |

- **Cross-checked labels.** Glasses and hand labels combine several independent signals instead of trusting one.
- **Hard cases got extra work.** The signals disagreed on glasses in 101,749 images, so I trained a separate classifier to settle them. On new people it had not seen, it agreed with a much larger reference model in 478 of 480 cases.
- **Checked by eye.** In a manual review of 200 images, hand labels were right for 98 of 98 positives and 92 of 95 negatives (7 unclear images not counted).
- **No leakage.** The split is by person, so nobody appears in both training and test data.

![Number of images per label combination](assets/distribution.png)

## Quick start

```python
import pandas as pd

df = pd.read_csv("labels.csv")
df = df[df.balanced == 1]  # remove this line to use all 663,149 images
train = df[df.split == "train"]
```

| Column | Meaning |
|---|---|
| `image` | path of the image |
| `person_id` | same person = same id |
| `split` | `train` / `val` / `test` |
| `glasses` | 1 = glasses or sunglasses, 0 = none |
| `hand_on_face` | 1 = a hand touches or covers part of the face, 0 = no |
| `balanced` | 1 = part of the balanced subset of 203,770 images |

## Good to know

- Labels were generated automatically and are not fully human-verified. Expect some errors.
- Faces are about 110 pixels wide in the source images, and almost all look straight at the camera.
- HaGRID states that its subjects are over 18. Ages were not verified independently.
- Please do not use this dataset to identify, track or profile people.

## Source and license

Derived from [HaGRID / HaGRIDv2](https://github.com/hukenovs/hagrid) by Kapitanov et al. Faces were cropped and resized, a subset was selected, and new labels were added. The dataset is shared under [the same license as HaGRID](https://github.com/hukenovs/hagrid/blob/master/license/en_us.pdf), a variant of CC BY-SA 4.0. The HaGRID authors do not endorse this project.

## Author

Prepared by **Selçuk Akbaş** ([Kaggle](https://www.kaggle.com/mselcukakbas)). If it helps your work, an upvote or a star is appreciated, and I would love to see what you build with it.

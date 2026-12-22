# SAGE - South Asian GI Endoscopy Dataset

**SAGE** is the first South Asian endoscopy dataset, collected at Dhulikhel Hospital, Nepal. It consists of 1,300 endoscopic images paired with rich, expert-validated annotations, including:

- 1,300 GI expert-annotated image captions
- 14,276 visual question–answer (VQA) pairs
- 18 labels for multi-label classification
- 14 classes for multi-class classification

---

## Folder Structure

```
SAGE/
|
|-- files/
|   |
|   |-- vqa.json
|   |     -> question-answer pairs per sample
|   |
|   |-- captions.json
|   |     -> image-level captions (endoscopic descriptions)
|   |
|   |-- classification.csv
|   |     -> multi-class and multi-label classification targets
|   |
|   |-- samples.csv
|   |     -> sample-level metadata and split information
|   |
|   |-- metadata.csv
|         -> patient-level demographic information
|
|-- images/
|   |
|   |-- patient_uuid_1/
|   |   |
|   |   |-- visit_uuid_1/
|   |   |   |
|   |   |   |-- sample_uuid_1/
|   |   |   |   |-- image.jpg   (endoscopic image)
|   |   |   |
|   |   |   |-- sample_uuid_2/
|   |   |       |-- image.jpg
|   |   |
|   |   |-- visit_uuid_2/
|   |       |
|   |       |-- sample_uuid_3/
|   |           |-- image.jpg
|   |
|   |-- patient_uuid_2/
|       |
|       |-- visit_uuid_3/
|           |
|           |-- sample_uuid_4/
|               |-- image.jpg
|
|-- README.md
|-- LICENSE.txt
|-- ETHICS.md
```

---

## Dataset Files

### Sample-Level Metadata - `files/samples.csv`

| Column | Description |
|---|---|
| `patient_uuid` | Unique patient identifier |
| `visit_uuid` | Unique visit identifier |
| `sample_uuid` | Unique sample identifier |
| `split` | Dataset split: `train` or `test` |
| `relative_timestamp` | Capture timestamp of the sample, relative to t = 0 for the first image in a visit |

This table can also be explored via the **Tables** section of our Synapse repository.

### Patient-Level Metadata - `files/metadata.csv`

Contains patient-level demographic information.

### Visual Question Answering - `files/vqa.json`

A JSON object keyed by `sample_uuid`. Each value is a list of question–answer objects associated with that image, where each object contains a `question` and its corresponding `answer`.

The standard question set covers the following topics:

1. What is the visibility in the image? If there are any obstructions reducing visibility, what are they?
2. Does this image show a specific anatomical section?
3. Are anatomical landmarks visible in the image? If yes, describe the landmark and its color.
4. Are there any polyps present in the image? If yes, how many, where in the image, and what is their PARIS classification?
5. Are there any instruments present in the image? If yes, describe each one, including the instrument name, location, action, and target (if visible).
6. Are there any vascular abnormalities present in the image? If found, describe the abnormality along with its color and position.
7. Are there any other structural abnormalities? If found, describe the abnormality along with its color and position.
8. Are there any growth- or tumor-related abnormalities in the image? If found, describe the abnormality along with its color and position.
9. Are there any other abnormalities present apart from structural, vascular, and growth/tumor-related ones? If found, describe the abnormality along with its color and position.
10. Are there any signs of inflammation?
11. Are there any signs of infection?

### Captions - `files/captions.json`

A JSON object keyed by `sample_uuid`. Each value is an object containing:

| Field | Description |
|---|---|
| `gpt_description` | AI-generated draft description |
| `correct_description` | Description reviewed and corrected by a GI expert |
| `annotation` | List of spans marking hallucination and their exper-corrected replacements |

Each item in the `annotation` list is a span dict with these fields:
 
| Field | Type | Meaning |
|---|---|---|
| `text` | string | The original (GPT) text for this span. |
| `hallucinated` | bool | `true` if this span differs from the corrected version, `false` if it's unchanged. |
| `corrected` | string \| null | What the reviewer changed this span to. `null` when `hallucinated` is `false`. |
| `omission` | bool | `true` only when `hallucinated` is `true`, `text` is empty, and `corrected` is non-empty, meaning the reviewer **added** content the model never wrote at all (not a fix to existing text). |

### Classification - `files/classification.csv`

Contains multi-class and multi-label classification targets per `sample_uuid`, with columns `labels` (multi-label) and `class` (multi-class).

**Multi-label classification (18 labels):**

`blood`, `colon`, `diverticulum`, `duodenum`, `esophagitis`, `esophagus`, `foreign-body`, `fundus`, `gej`, `growth`, `inflammation`, `instrument`, `polyp`, `pylorus`, `rectum`, `stomach`, `ulcer`, `z-line`

**Multi-class classification (14 classes):**

`colon-normal`, `diverticulum`, `duodenum`, `esophagitis`, `foreign-body`, `fundus-retroflexion`, `growth`, `inflammation`, `instrument`, `polyp`, `pylorus-normal`, `rectum-retroflexion`, `ulcer`, `z-line-normal`

---

## Code

A PyTorch `Dataset` implementation for loading and working with SAGE is available in our code repository:
[https://github.com/bhattarailab/SAGE](https://github.com/bhattarailab/SAGE)

## License

See [`LICENSE.txt`](./LICENSE.txt) for usage terms.

## Ethics

See [`ETHICS.md`](./ETHICS.md)
Detailed specifications for each competition challenge.

**Contents**
- [Overview](#overview)
- [ASR](#asr)
  - [Track variations](#track-variations)
  - [Scoring](#scoring)
  - [Input](#input)
  - [Output](#output)
- [CV](#cv)
  - [Track variations](#track-variations-1)
  - [Scoring](#scoring-1)
  - [Input](#input-1)
  - [Output](#output-1)
- [OCR](#ocr)
  - [Document layouts](#document-layouts)
  - [Training data](#training-data)
  - [Track variations](#track-variations-2)
  - [Scoring](#scoring-2)
  - [Input](#input-2)
  - [Output](#output-2)
- [RL](#rl)
  - [Observation Space](#observation-space)
  - [Action Space](#action-space)
  - [Rewards](#rewards)
  - [Notes](#notes)
  - [Track variations](#track-variations-3)
  - [Scoring](#scoring-3)
  - [Input](#input-3)
  - [Output](#output-3)

## Overview

Your TIL-AI 2025 mission consists of four challenges across distinct fields of study in artificial intelligence: automatic speech recognition (ASR), computer vision (CV), optical character recognition (OCR), and reinforcement learning (RL).

A copy of the interface formats is provided in the `README.md` file in each model's directory in the [`til-ai/til-25`](https://github.com/til-ai/til-25) template repository. These copies are provided for your convenience; if there is a conflict in meaning between the copy in `README.md` and the specifications in this document, this document shall take precedence.

## ASR

Your Automatic Speech Recognition challenge is to transcribe a noisy recording of speech.

Given an audio file, your model is expected to produce a text transcript of what was spoken.

All speech will be in English, but the speaker may speak with a variety of accents. In each audio file, there is only one speaker.

### Track variations

### Scoring

Your ASR model is scored based on the accuracy of its transcript. The score is calculated by... TODO

<details>

<summary>Interface formats</summary>

### Input

The input is sent via a POST request to the `/asr` route on port `5001`.

The input is a JSON object with this structure:

```JSON
{
  "instances": [
    {
      "key": 0,
      "b64": "BASE64_ENCODED_AUDIO"
    },
    ...
  ]
}
```

The `"b64"` key of each object in `"instances"` contains a base-64 encoded WAV audio file, single channel, sampled at 16 kHz. The audio is English speech to be transcribed.

The length of the `"instances"` array is indeterminate.

### Output

Your route handler function must return a `dict` with this structure:

```Python
{
    "predictions": [
        "Predicted transcript.",
        ...
    ]
}
```

Each string in `"predictions"` is the ASR transcription for the corresponding audio file.

The order of predictions in `"predictions"` must be the same as the order of objects in the `"instances"` object in the input JSON. There must be one prediction for every input.

</details>

## CV

Your CV challenge is to detect and classify objects in an image.

Given an image of a scene, your model is expected to produce the bounding box and predicted category of every occurrence an object belonging to the Target List. Your output is expected to contain the following values:

* $(x, y)$: The coordinates (in pixels) of the top-left corner of the predicted bounding box.
* $(w, h)$: The width and height (in pixels) of the predicted bounding box.
* `category_id`: The index of the predicted category in the Target List.

For the purposes of your CV output, treat all bounding box coordinates as being zero-indexed. That is, $(x, y) = (0, 0)$ means the top-left corner of the bounding box is at the top-left corner of the image. $x$ is the horizontal axis and $y$ is the vertical.

TODO target list

There may be zero, one, or more targets in each scene.

### Track variations

### Scoring

Scoring... TODO

<details>

<summary>Interface formats</summary>

### Input

The input is sent via a POST request to the `/cv` route on port `5002`.

The input is a JSON object with this structure:

```JSON
{
  "instances": [
    {
      "key": 0,
      "b64": "BASE64_ENCODED_IMAGE"
    },
    ...
  ]
}
```

The `"b64"` key of each object in `"instances"` contains a base-64 encoded JPG image, at a size of 1520 by 870 pixels (width by height), with 3-channel (RGB) 8-bit color depth. The image is a scene in which to perform object detection and classification.

The length of the `"instances"` array is indeterminate.

### Output

Your route handler function must return a `dict` with this structure:

```Python
{
    "predictions": [
        [
            {
                "bbox": [x, y, w, h],
                "category_id": category_id
            },
            ...
        ],
        ...
    ]
}
```

Where `x`, `y`, `w`, `h`, and `category_id` are of type `int`, representing the coordinates, dimensions, and predicted category of each detected object.

Your model is expected to output predictions for every object (of which there may be zero, one, or multiple) in each image scene. If your model detects no objects in a scene, your handler should output an empty list for the corresponding prediction.

The order of predictions in `"predictions"` must match the order in the `"instances"` object in the input JSON. There must be one prediction for every input.

</details>

## OCR

Your OCR challenge is to read text in a scanned document.

Given an image of a scanned document, your model is expected to produce a single string transcription of the contents of the document.

fonts

scanned not skewed. rotations?

english, numerals and punctuation present

### Document layouts

### Training data

Provided with each image are word-, line-, and paragraph-level bounding boxes which you can use to train your OCR model. This data is provided in hOCR format, though you can easily convert it to other formats as necessary. [Read more about hOCR.](https://en.wikipedia.org/wiki/HOCR)

### Track variations

### Scoring

TODO

<details>

<summary>Interface formats</summary>

### Input

The input is sent via a POST request to the `/ocr` route on port `5003`.

The input is a JSON object with this structure:

```JSON
{
  "instances": [
    {
      "key": 0,
      "b64": "BASE64_ENCODED_IMAGE"
    }
  ]
}
```

The `"b64"` key of each object in `"instances"` contains a base-64 encoded JPG image, at a size of 2481 by 3544 pixels (width by height), with single-channel (grayscale) 8-bit color depth. The image is a scan of a document containing text.

The length of the `"instances"` array is indeterminate.

### Output

Your route handler function must return a `dict` with this structure:

```Python
{
    "predictions": [
        "Predicted transcript one.",
        "Predicted transcript two."
    ]
}
```

Each string in `"predictions"` is the OCR prediction for the corresponding image.

The order of predictions in `"predictions"` must match the order in the `"instances"` object in the input JSON. There must be one prediction for every input.

</details>

## RL

### Observation Space

This environment uses a discrete observation space. Observations are composed as follows:

consist of 4 stacked frames of the following:

A 3×5 vision area centering on the agent, which can see 1 tile in each direction except forward, where they can see 3 tiles ahead. Each tile is essentially a `uint8` binary flag, where the last 2 bits denote tile information, while the other 6 bits have tile occupancy and wall information.

| Value of last 2 bits | Meaning            |
| -------------------- | ------------------ |
| 0                    | No vision          |
| 1                    | Empty tile         |
| 2                    | Recon (1 point)    |
| 3                    | Mission (5 points) |

| Power of 2 | Value | Meaning         |
| ---------- | ----- | --------------- |
| 2          | 4     | Scout           |
| 3          | 8     | Guard           |
| 4          | 16    | Has right wall  |
| 5          | 32    | Has bottom wall |
| 6          | 64    | Has left wall   |
| 7          | 128   | Has top wall    |

There is also a direction value provided:

| value | meaning |
| ----- | ------- |
| 0     | right   |
| 1     | down    |
| 2     | left    |
| 3     | up      |

There is also a 0-1 value representing whether the agent is currently a scout or a guard. This won't change within a round.

| value | meaning |
| ----- | ------- |
| 0     | scout   |
| 1     | guard   |

### Action Space

This environment uses a discrete action space.

On your agent's turn, it should choose from one of the following 5 actions, and their corresponding integer:

| Value (int) | Action        |
| ----------- | ------------- |
| 0           | Move forward  |
| 1           | Move backward |
| 2           | Turn left     |
| 3           | Turn right    |
| 4           | Stay          |

The `forward` and `backward` actions move one grid square in the direction the agent is facing (or in the opposite direction, in the case of `backward`). The `left` and `right` actions rotate the agent 90 degrees to each direction. The `stay` action results in the agent staying in place.

### Rewards

Note that, for the purpose of your training loop, you are able to modify the reward function however you wish to shape the training of your agent(s). However, for the Qualifier evaluations, these are the rewards that will be used.

| Outcome                          | Scout Reward | Guard Reward |
| -------------------------------- | ------------ | ------------ |
| Scout acquires a recon point     | 1            | 0            |
| Scout acquires a special mission | 5            | 0            |
| Scout captured by Guard          | -50          | 50           |

For the Semi-Finals or Grand Finals, the scoring will be similar, but the exact amount of points received by your team from special missions will be dependent on your other models' performance on the special mission.

### Notes

The container containing your trained RL agent is likely to be independent of the environment, and thus can have a more limited set of requirements/packages installed solely for inference.

### Track variations

### Scoring

<details>

<summary>Interface formats</summary>

### Input

The input is sent via a POST request to the `/rl` route on port `5004`.

The input is a JSON object with this structure:

<!-- TODO: update this and delete this comment. -->

```JSON
{
  "instances": [
    {
      "observation": {
        "ryan": 0,
        "todo": "this"
      }
    }
  ]
}
```

The observation is a representation of the inputs the agent senses in its environment. See the [challenge specifications](https://github.com/til-ai/til-25/wiki/Challenge-specifications) in the Wiki for the meaning of each key.

The length of the `"instances"` array is 1.

### Output

Your route handler function must return a `dict` with this structure:

```Python
{
    "predictions": [
        {
            "action": 0
        }
    ]
}
```

The action is an integer representing the next movement your agent intends to take. See the [challenge specifications](https://github.com/til-ai/til-25/wiki/Challenge-specifications) in the Wiki for the possible values.

</details>

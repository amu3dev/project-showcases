# Mobile AI / AR Research

A set of related mobile prototypes investigating how computer vision and contextual augmented-reality overlays could support a smart-glasses-style experience on an ordinary device.

## Projects

| Prototype | Focus |
| --- | --- |
| ThinkSight Touch AR | Camera-based touch overlay exploration |
| ThinkSight | Mobile object-detection exploration |
| InSightARLeans | Camera and contextual overlay iteration |
| InSightARLeans51 | Integrated real-time object recognition, information overlays, snapshot and gallery/sharing flows |

## Engineering

React Native, Expo, Expo Camera, TensorFlow.js, COCO-SSD and SVG. The final integration separates the camera, recognition and presentation concerns.

## Verification and readiness

The InSightARLeans51 project summary records completion of its refactor backlog and internal demonstration readiness in May 2025. The other projects are R&D prototypes, not separate commercial releases.

**Status:** internal prototypes; no public app-store release or deployed customer usage is claimed. This repository documents the research; implementation source remains private.

## Product capture

![Actual InSightARLeans51 AI model selection dialog](../assets/mobile-ai-ar/model-chooser.png)

Actual model-selection interface captured from the Android prototype running locally, cropped to the dialog. The capture demonstrates model selection; the emulator camera preview was unavailable, so it is not evidence of live object detection.

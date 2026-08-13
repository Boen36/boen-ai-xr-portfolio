# Cross-platform Hand Pose & 3D Retargeting

> `R&D / Productized Prototype` · Sanitized private R&D case study

## Context

The goal is to let hand-tracking results from different sources drive 3D hand models with different skeletons, while reusing as much of the pipeline as possible across Unity, native mobile, and browser AR environments.

The difficult part is not merely detecting 21 landmarks. Camera orientation, mirroring, coordinate systems, bone axes, bind poses, temporal jitter, device performance, and backend differences all affect whether the resulting hand feels correct.

## My Role

- Defined the product scope, layered architecture, and milestone acceptance criteria;
- Designed common frame-input, hand-observation, and pose-result structures;
- Built a Python cloud-inference service with real and mock backend adapters;
- Built Unity runtime components for input, cloud requests, smoothing, rendering, and model driving;
- Implemented or designed native observation, ONNX Runtime bridges, and EasyAR input adapters;
- Explored reusable rig mapping, calibration profiles, and cross-engine retargeting boundaries.

## Sanitized Architecture

```mermaid
flowchart LR
    A["Camera / AR Frame"] --> B["Frame Normalization"]
    B --> C1["Native Pose Backend"]
    B --> C2["Cloud Reconstruction Service"]
    C1 --> D["Canonical Hand Pose"]
    C2 --> D
    D --> E["Smoothing & Stabilization"]
    E --> F["Rig Mapping Profile"]
    F --> G1["Unity Retargeter"]
    F --> G2["WebAR Retargeter - validation path"]
```

## Key Engineering Problems

### Decoupling tracking output from the target rig

An inference backend should not know which bones exist in the target model, and a model driver should not depend on one model's raw output. A canonical pose layer allows pose sources and target rigs to evolve independently.

### Explicit coordinate and mirror transforms

Front cameras, AR textures, display orientation, image crops, and Unity world coordinates introduce several transformations. The project models those transformations explicitly and pairs them with debug views and synthetic inputs, avoiding scattered sign and rotation patches.

### Cloud reconstruction versus local tracking

Cloud inference can return richer pose or mesh information but adds latency and privacy costs. Local inference responds quickly but is constrained by device compute and model size. A shared pose-source interface makes the choice scenario-dependent rather than permanent.

### Rig differences are product constraints

Hand models differ in bone naming, axes, bind poses, and optional joints. A rig profile expresses those differences with explicit mapping and calibration information while refusing out-of-scope tasks such as repairing broken topology or skin weights at runtime.

## Implemented and Still Under Validation

### Implemented engineering paths

- Cloud-inference API, input guards, mock/real adapters, and foundational tests;
- Unity frame input, cloud client, result models, smoothing, rendering, and debugging components;
- EasyAR/camera integration samples and mobile-native bridge exploration;
- Local Unity inference, bone mapping, and retargeting prototypes.

### Still under validation

- A self-service rig-profile workflow for arbitrary third-party hand assets;
- A browser-native WebAR retargeter sharing a portable profile with Unity;
- Complete cross-device latency, performance, and long-running stability benchmarks.

These boundaries deliberately separate working engineering paths from the product north star.

## Disclosure

This case study contains no private source code, internal server information, model weights, commercial media, or unlicensed third-party assets. The architecture is a conceptual recreation.

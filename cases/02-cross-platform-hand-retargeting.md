[简体中文](02-cross-platform-hand-retargeting.zh-CN.md) · [All projects](../README.md)

# Hand pose and 3D retargeting

*Research prototype*

## Why can a tracked finger bend sideways?

An index finger can curl toward the palm on camera and still bend sideways on the Unity hand. A mirrored input and a target bone with a different local axis can produce similar errors on screen.

I gave local inference and cloud reconstruction a common pose representation. Unity then translates that pose into rotations for the target skeleton. I can hold the rig fixed and switch pose sources to isolate a tracking difference, or hold the pose fixed and inspect the palm and a single finger’s bind orientation.

## Choosing a model for live inference

I compared a lightweight model’s poses against a reference model on controlled inputs and measured inference time separately. That comparison informed the default model for the native real-time path. Camera capture, scheduling and rendering also contribute to the delay a user sees.

The Unity rig driver is a working prototype. Shared WebAR mapping, self-service support for arbitrary rigs and sustained performance across devices still need validation.

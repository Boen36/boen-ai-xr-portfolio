# Local Voice-interactive Desktop Pet

> `Product MVP` · Additional project

## Summary

A local desktop companion for live-streaming scenarios: when the host says a fixed command, the character plays a deterministic animation and reliably returns to the same idle pose.

Its value is not simply that it is a cute desktop pet. It combines local speech processing, animation integrity, transparent windows, runtime diagnostics, and acceptance criteria for a real live-streaming environment.

## Engineering Highlights

- Rust + Tauri + React desktop architecture;
- Local VAD, audio resampling, and keyword spotting without an online speech service;
- Validation of animation start/end pose, meaningful intermediate frames, and asset hashes;
- Cooldowns, busy-state dropping, emergency hide, and window-state restoration;
- FRR/FAR evaluation tooling using real voice samples without publishing the audio;
- Windows build verification, runtime diagnostics, and long-running soak-test workflow.

## Current Boundary

This is an engineering and product MVP. Final compatibility testing in the target live-streaming environment is not complete, so the project does not claim production-grade integration or a fixed recognition-accuracy result.

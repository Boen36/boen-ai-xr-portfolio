[简体中文](ar-content-delivery.zh-CN.md) · [All projects](../README.md)

# AR content builds and updates

*Cross-platform builds · iPad update verified*

## What should a reader download when one clip changes?

Downloading a whole book for one replacement clip costs the reader time and bandwidth.

I separated reusable content from replaceable media and tied each content version to a manifest. I packaged the tools so another environment could reproduce the build.

## Outcome

Independent builds produced iOS and Android packages. In an iPad check, updating fetched only the replacement media and reverting to the cached version required no media download. Android playback still needs a device check.

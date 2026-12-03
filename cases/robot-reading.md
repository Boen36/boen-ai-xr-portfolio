[简体中文](robot-reading.zh-CN.md) · [All projects](../README.md)

# An AI reading companion robot and an AR picture book

*Core developer · hardware integration*

## Recovering frames the tablet missed

During a reading session, the robot records images while the tablet receives the latest frames. Reading can continue through a missed frame. I implemented reconciliation in Swift: at the end of the session, the tablet matches frame identifiers against the robot’s archive, keeps what it already received and retrieves the gaps.

The two devices also need to agree on where the reader is. The tablet sends start, page and stop commands over Bluetooth and updates its state when the robot acknowledges them. I exercised the command sequence and reconnection with a diagnostic tool during hardware integration.

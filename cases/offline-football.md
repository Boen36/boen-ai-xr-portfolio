[简体中文](offline-football.zh-CN.md) · [All projects](../README.md)

# Offline iPad football games for an international client

*Client delivery*

## Turning a design note into a scoring rule

During an English-language review of the leaderboard, the client specified that time spent warming up should be excluded from a player’s total. I stored warm-up completion separately and calculated the total from the five scored games. A regression check covered leaving and reloading after warm-up: the warm-up stayed complete, while elapsed competition time and game progress stayed unchanged.

I delivered five offline football games and the shared leaderboard on the agreed date. Later TestFlight builds refined how players resume a session, hand over the iPad and retain their own scores.

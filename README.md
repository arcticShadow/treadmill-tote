# Treadmill Tote

A party betting game for YouTube race videos: Hot Wheels treadmills, marble runs, duck races, flag battles and more. Everyone starts with the same bankroll, bets Win or Place on each competitor, watches the race, then the result is revealed and paid out.

- **Single player** with a shareable seed (`ABCDE-10`): the same seed gives the same races in the same order, so friends can compare bankrolls.
- **Online multiplayer**: the host creates a room, friends join with the code or invite link from any device. Realtime sync uses MQTT over WebSockets via the public HiveMQ broker (MQTT.js loaded from unpkg); the host's browser is the referee, so the host keeps their tab open.

Race results are stored encoded in `index.html` so nobody spoils them by glancing at the source. Static site, no build step: served by GitHub Pages.

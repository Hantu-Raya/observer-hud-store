# Observer HUD store

Save pages for [Observer HUD](https://github.com/Hantu-Raya/deadlock-night-shift-hackathon), a Deadlock spectator HUD mod. The HUD loads a page in a hidden browser panel, sends a request in the URL fragment and reads the reply from the page title. Everything is kept in the localStorage of Steam's browser profile on the observer's PC; nothing is sent to a server.

| Page | Keeps |
|---|---|
| [`v2/`](v2/) | The editor's whole setup (`hantu.observer_hud.v2/state`) and recent match cards (`hantu.observer_hud.v2/matches`) |
| [`v1/`](v1/) | The version 1 setup (`hantu.observer_hud.v1/state`), which `v2/` reads once to migrate |
| [`board/`](board/) | The post-game board's row layout. Its item lookup is the only request a page sends: one player's purchases from deadlock-api's public match metadata |

The pages are copies of `observer_hud/scripts/fixtures/store/` in the mod's repository, where the validator tests them.

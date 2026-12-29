# Tested VR games: how `tested_vr_games.json` works

The app's Steam library has a **Tested VR** filter. It lists the games in this file that the user owns, installed ones first.
The status shows on the game's cover, and the status and notes show on the game's page.

The app downloads the file once each time it starts, so a change shows after the app is restarted.

---

## Template

Copy this line into `"games"` and fill it in:

```json
{ "steamId": 0, "name": "Game name", "status": "Playable", "notes": "" },
```

| Field | Needed? | Limit | What it is |
|---|---|---|---|
| `steamId` | **yes** | number | The Steam App ID. The app finds the game by this. |
| `name` | no | none | Only for us, to find the line. The app shows Steam's own name. |
| `status` | **yes** | **24 characters** | Shown on the cover. See below. |
| `notes` | no | **200 characters** | Shown on the game's page. Leave as `""` for none. |

Longer text is cut off with `…` in the app, so put what the user must do first.

## Status

Any text works. These are the ones from our spreadsheet:

`Playable`, `Playable with hacks`, `Not playable yet`, `Not playable`, `Don't start`

A status that starts with `Playable` is green. Everything else is orange.

## Rules

- Every line except the **last** one ends with a comma.
- Inside notes, write `\"` for a quote mark, and keep it on one line.
- A game with no Steam App ID can't be matched, so leave it out. A line with no `steamId` or `status` is skipped.
- List each game once. If it's there twice, the last one is used.
- The `"template"` line at the top of the file is ignored by the app.
- Check the file is valid JSON before you push (paste it into https://jsonlint.com). If it isn't, the app keeps the last list it downloaded.

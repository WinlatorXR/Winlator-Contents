# Downloader groups: how the "Groups" entry works

The Downloader puts each tab's list under headings, like **WXR essentials**, **DXVK 3** and **Other**.
You set those headings with one entry in `contents.json`, the one with `"type": "Groups"`.

Older app versions skip this entry, so changing it can't break their lists.
Just keep `contents.json` valid JSON: one missing comma or bracket empties the list for **every** version.

---

## 1. What it looks like

It's one entry in the list, next to all the others (it is at the bottom of the file):

```json
{
  "type": "Groups",
  "groups": [
    { "title": "DXVK 3", "tab": "DXVK", "items": ["3.*"] },
    { "title": "DXVK 2", "tab": "DXVK", "items": ["2.*"] }
  ]
}
```

- `"type": "Groups"` tells the app this is the groups entry.
- `"groups"` is the list of headings. **Each line inside it is one heading.**

> Never add `remoteUrl`, `verName` or `verCode` to this entry. If you do, older versions will try to treat it as a download.

---

## 2. One group, field by field

```json
{ "title": "Quest 3 and PICO 4 Ultra", "tab": "Drivers", "headsets": ["QUEST_3", "PICO_4_ULTRA"], "items": ["*Quest3*"] }
```

| Field | Needed? | Type | What it does |
|---|---|---|---|
| `title` | **yes** | text | The heading shown in the list. A group with no title is skipped. |
| `tab` | yes (or `tabs`) | text | Which tab the group goes on. See the table in section 3. |
| `tabs` | instead of `tab` | list of text | Use this when one group goes on more than one type, e.g. `["Wine", "Proton"]`. |
| `items` | **yes** | list of text | Name patterns. Everything whose name matches goes under this heading. See section 4. |
| `headsets` | no | list of text | Puts this group **at the top** on these headsets. Every other headset still shows it, lower down. See section 5. |

Text goes in `"quotes"`. A list goes in `[square brackets]`, with commas between the items.
`"tab": "DXVK"` and `"tabs": ["DXVK"]` mean the same thing.

---

## 3. What to write for `tab`

Use the **type** name, as it's written in the `"type"` of the entries in `contents.json`. Upper or lower case doesn't matter.

| Downloader tab | Write in `tab` / `tabs` |
|---|---|
| Wine / Proton | `Wine`, `Proton` |
| Runtimes | `Runtime`, `Goldberg`, `OpenComposite`, `OXRWXR`, `SteamClient`, `UEVR` |
| DXVK | `DXVK` |
| VKD3D | `VKD3D` |
| Box64 | `Box64`, `WOWBox64` (each gets its own headings on that tab) |
| FEX | `FEXCore` |
| Drivers | `Drivers` |
| Installers / Mods | `Installer`, `Mod` |

A tab that has more than one type (like Runtimes) shows a group if **any** of its `tabs` are on it.

---

## 4. Writing `items` (name patterns)

A pattern is matched against an item's name (its `verName`, or its file name). Upper or lower case doesn't matter.

- `*` means **"anything, or nothing"**.
- Without a `*`, the name has to match **exactly**.

| Pattern | Matches | Doesn't match |
|---|---|---|
| `3.*` | `3.1-a6xx`, `3.2.1-arm64ec` | `proton-3.0a` (doesn't **start** with `3.`) |
| `*-3.*` | `proton-3.0a.wcp`, `arm64ec-3.0a.wcp` | `3.0.1-gamesir` |
| `*arm64ec*` | anything with `arm64ec` anywhere in it | |
| `*nightly*` | `2610-nightly`, `2601-aabdded-nightly` | `2610` |
| `Visual C++*` | `Visual C++ x64`, `Visual C++ ARM64` | `Microsoft Visual C++` |
| `0.4.4` | `0.4.4` only | `0.4.4-fix` |

**Order inside the list:** items are shown in the order of your patterns.
With `["*Quest3*", "*Pico4Ultra*"]`, the Quest3 drivers come first, then the Pico4Ultra ones.

---

## 5. `headsets`

Use these names (from the app's headset detection):

`QUEST_1`, `QUEST_2`, `QUEST_3`, `QUEST_PRO`, `PICO_NEO_3_LINK`, `PICO_4`, `PICO_4_ULTRA`, `GALAXY_XR`

You can also write just the **start** of a name to cover a whole family:
- `QUEST` = every Quest
- `PICO` = every PICO
- `PICO_4` = PICO 4 **and** PICO 4 Ultra (both start with `PICO_4`)

---

## 6. The order things appear in on a tab

1. Groups with a `headsets` entry for **the headset in use**
2. **WXR essentials**: what comes with the app that no group took
3. The other groups, in the order they're written in `"groups"`
4. **Other**: everything no group took

Each item goes under the **first** group (top to bottom) with a pattern that matches it, and only that one.
So put narrow groups above broad ones. For example, `"*wxr-vr*"` (PC VR) sits above `"*arm64ec*"`, otherwise the PC VR Proton would end up under Arm64EC.

A group with nothing in it on a tab is not shown at all.

> Groups can take items that come **with the app** too. That pulls them out of WXR essentials and under your heading (they still show their tick).
> If something should stay under WXR essentials, make sure no pattern matches it.

---

## 7. Adding a group: checklist

1. Copy a line in `"groups"` and change `title`, `tab` and `items`.
2. Every line except the **last** one in `"groups"` ends with a comma.
3. Put it **above** any broader group on the same tab that would also match its items.
4. Check the file is valid JSON before you push (paste it into https://jsonlint.com or run `node -e "JSON.parse(require('fs').readFileSync('contents.json','utf8'))"`).

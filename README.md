# Retro Deck Hub - hub content

Every Retro Deck Hub reads `hub.json` from this repository when it starts and shows it in the hub:

| Section in hub.json | Where it shows |
| --- | --- |
| `ArcadeUpdates` | "Arcade Updates" card (left) and the Arcade Updates tab of the news window |
| `Announcements` | "Announcements" card (right) and the Announcements tab |
| `Tools` | the four "Tutorials and Tools" cards |
| `Store` | the four "RETRO DECK HUB STORE" cards (each opens `Url` in the web browser) |
| `Upcoming` | "Upcoming Soon" (up to four cards) |

Rules
- Pictures go in the `images` folder; name them in `Image` as `images/name.png` (png, jpg, webp).
  A changed picture needs a new file name, an arcade keeps a picture it already has.
- `Tools` paths are a web address or a path on the drive, starting at the Playnite folder
  (`Tools/Retro Gunner GUI.exe`, `../!!!INSTRUCTIONS!!!`). A file with any other path is refused.
- `Url` must be a web address.
- Keep the file valid JSON. An arcade that cannot read the file keeps its last good copy.
- Changes show at the next start of an arcade (GitHub can take about five minutes to serve a change).

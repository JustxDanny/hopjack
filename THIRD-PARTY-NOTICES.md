# Third-party notices

EarHop's own code is MIT (see [LICENSE](LICENSE)). It ships two third-party
binaries in `bin/` so that the project works without an install step. They are
**not** covered by EarHop's MIT licence — each keeps its own terms, reproduced
below.

If you fork, repackage, or redistribute EarHop, read this section first.

---

## AutoHotkey v2 — `bin/AutoHotkey64.exe`

- **Upstream:** <https://www.autohotkey.com/>
- **Licence:** GNU General Public License v2.0 or later
- **Full text:** <https://www.autohotkey.com/docs/v2/license.htm>

Bundled unmodified as the portable interpreter for `toggle.ahk`. AutoHotkey's
own licence explicitly permits distributing the interpreter alongside scripts;
the GPL applies to the interpreter binary, not to `toggle.ahk` or the rest of
this repository.

If you redistribute EarHop, keep this notice and point users at the AutoHotkey
source.

## SoundVolumeView — `bin/SoundVolumeView.exe`

- **Upstream:** NirSoft — <https://www.nirsoft.net/utils/sound_volume_view.html>
- **Licence:** NirSoft freeware terms

Used to read and set the Windows default playback device. NirSoft's terms allow
free personal and commercial use and allow distribution "as long as you don't
charge anything for it" and the package is distributed unmodified, with the
original files intact.

**They do not permit distributing it inside another package without
permission.** EarHop bundles it for convenience; if you republish EarHop under
your own name, ask NirSoft first, or drop the binary and have your users
download it themselves from the link above.

---

## A note on antivirus warnings

Both binaries are periodically flagged by SmartScreen and by some antivirus
engines. Neither is malware — AutoHotkey is flagged because scripting engines
can automate input, and NirSoft tools are flagged because they read system
configuration. Both are widely used, signed by their authors, and downloadable
from the official links above if you would rather verify them yourself than
trust the copies in this repo.

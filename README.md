# williamshillsoftware.com

Static site for Williams Hill Software LLC, served by GitHub Pages (custom domain
in `CNAME`; `.nojekyll` serves the files as-is).

Apps: **CardiacStudy: DICOM Viewer** (installed as CardiacStudy Player) and
**CardiacStudy: DICOM De-ID** (installed as CardiacStudy De-ID).

| Page | URL | Used for |
| --- | --- | --- |
| `index.html` | https://williamshillsoftware.com/ | Developer home |
| `cardiacstudy-player/index.html` | https://williamshillsoftware.com/cardiacstudy-player/ | App Store **Support URL** and **Marketing URL** |
| `cardiacstudy-player/privacy.html` | https://williamshillsoftware.com/cardiacstudy-player/privacy.html | App Store **Privacy Policy URL** |
| `cardiacstudy-pro/index.html` | https://williamshillsoftware.com/cardiacstudy-pro/ | CardiacStudy PRO, coming soon: the landing page for PRO ads (AuntMinnie) |
| `cardiacstudy-de-id/index.html` | https://williamshillsoftware.com/cardiacstudy-de-id/ | De-ID **Support URL** and **Marketing URL** |
| `cardiacstudy-de-id/privacy.html` | https://williamshillsoftware.com/cardiacstudy-de-id/privacy.html | De-ID **Privacy Policy URL** |

These files are copies from the MacAngioViewSwift repo; re-copy them when the
originals change:

| Site file | Source |
| --- | --- |
| `cardiacstudy-player/DICOM_CONFORMANCE.pdf` | `docs/DICOM_CONFORMANCE.pdf` |
| `cardiacstudy-player/CardiacStudyPlayer-Cardiology-Training-Guide.pdf` | `docs/CardiacStudyPlayer-Cardiology-Training-Guide.pdf` |
| `cardiacstudy-player/icon.png` | `tools/app_icon_1024.png`, scaled to 256 px |
| `cardiacstudy-player/media/*.jpg` (screenshots) | `build/store-screenshots/*.png` (tools/store_screenshots.sh), saved as JPEG (`sips -s format jpeg -s formatOptions 82`) |
| `cardiacstudy-player/media/preview-*.mp4` | `build/store-previews/*.mov` (the App Store previews), `avconvert --preset Preset960x540` |
| `cardiacstudy-player/media/poster-*.jpg` | the preview's frame at 3 s |
| `cardiacstudy-player/windows/*.pdf` | WinAngioViewSwift `docs/windows/*.pdf` |

De-ID copies, from the studyscrub repo:

| Site file | Source |
| --- | --- |
| `cardiacstudy-de-id/icon.png` | `Scrubber/App/app_icon_1024.png`, scaled to 256 px |
| `cardiacstudy-de-id/media/*.jpg` (screenshots) | `dist/store-screenshots/*.png` (`Scrubber/App/store_screenshots.sh`, synthetic study), saved as JPEG (`sips -s format jpeg -s formatOptions 82`) |
| `cardiacstudy-de-id/sample-study.zip` | `dist/CardiacStudy-DeID-sample-study.zip` (`Scrubber/Windows/tools/make_tester_sample.py`): the synthetic demo study (no patient data) with a README of the steps, for Microsoft Store certification testers. Linked from the submission's notes, not from the page |

The De-ID page's feature text follows `docs/app-store-listing.md` in the
studyscrub repo. Once the app is released, add its store badge (home page and
product page) and replace "Coming soon" with the version.

`badges/` holds the stores' unaltered badges: Apple's "Download on the Mac App
Store" (toolbox.marketingtools.apple.com, black for light mode, white for
dark) and Microsoft's "Get it from Microsoft" (get.microsoft.com/images,
`en-us dark.svg` for light mode, `en-us light.svg` for dark).

The Versions section on the product page is written by hand: update it with
each release. The Mac version number also updates itself from Apple's lookup
API.

## Documents: always the latest

The training guides and conformance statements here are always the newest
versions, even when the copy bundled in a store build is older. Each time one
is re-rendered (in MacAngioViewSwift `docs/` or WinAngioViewSwift
`docs/windows/`), copy it here, keep its file name, and update its row in the
product page's Documentation table: the date or version in the link text,
and the same in the link's `?v=` (the guide's date, the conformance
statement's document version). The query string shows the version in the URL
and makes browsers fetch the new copy instead of a cached one.

PRO page copies (`cardiacstudy-pro/`), from the MacAngioViewSwift repo's `pro/3d` branch:

| Site file | Source |
| --- | --- |
| `cardiacstudy-pro/media/*.jpg` (screenshots) | `docs/store-media/pro/*.png` (tools/pro_store_media.sh), saved as JPEG (`sips -s format jpeg -s formatOptions 82`) |
| `cardiacstudy-pro/media/preview-mpr.mp4` | `build/pro-store/previews/preview-2-mpr.mov`, `avconvert --preset Preset960x540` |
| `cardiacstudy-pro/media/poster-mpr.jpg` | the preview's frame at 14 s (MPR with measurements) |

The feature text follows `docs/store-listing-3d.md`. It names no price and doesn't say
whether PRO is a separate app or an in-app unlock (still undecided). Ads link here with
utm_ tags (utm_source=auntminnie&utm_medium=display&utm_campaign=pro-launch&utm_content=...),
which GA4 reads by itself; the page also sends a `pro_notify_click` event for the
"Email me when PRO is released" link. The calcium picture is NLST (CC BY 4.0): keep the
credit at the foot of the page. On release, replace "Coming soon" with the store badges.

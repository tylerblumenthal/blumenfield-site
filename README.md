# blumenfieldstudios.com

The Blumenfield Studios website: plain HTML and CSS, no build step. GitHub Pages serves it from this folder.

## Pages

| URL | File | Used for |
| --- | --- | --- |
| `/` | `index.html` | Home: a card per app |
| `/zoonomics/` | `zoonomics/index.html` | The game's page (App Store Connect → Marketing URL) |
| `/zoonomics/support/` | `zoonomics/support/index.html` | Support URL in App Store Connect |
| `/zoonomics/privacy/` | `zoonomics/privacy/index.html` | Privacy Policy URL in App Store Connect |
| `/app-ads.txt` | `app-ads.txt` (not yet) | AdMob's check; add the one line AdMob gives |

## To do

- **app-ads.txt:** AdMob → Apps → View all apps → app-ads.txt gives one line (`google.com, pub-…, DIRECT, f08c47fec0942fa0`).
  Save it as `app-ads.txt` in this folder.
- **Privacy policy:** replace the summary on `zoonomics/privacy/` with the Termly policy (or embed it), naming the
  company by its legal name.
- **After the LLC rename is approved:** change the footer to "© Blumenfield Studios, LLC" on every page.
- **When Zoonomics is on the App Store:** swap "Coming soon" for the App Store link on the home page and the game page.
- **Stream Smart:** its card links to usestreamsmart.com; add an icon and an App Store link if you like.

## Preview on the computer

`python -m http.server 8090` in this folder, then open http://localhost:8090.

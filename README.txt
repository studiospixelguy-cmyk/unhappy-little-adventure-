UNHAPPY LITTLE ADVENTURE - WEBSITE

WHAT IS IN HERE
  index.html      landing page
  styles.css      all styling
  play/           the Godot web build (keep every file, never rename)
  downloads/      the Windows, Linux and Android builds plus SHA256SUMS.txt
  assets/         site images
  channel-kit/    YouTube artwork (not used by the page)
  .nojekyll       stops GitHub Pages from filtering files

No file here is over 100 MB. The desktop builds are zipped on purpose: GitHub
rejects any single file over 100 MB, and the raw .exe is 107 MB. Inside each zip
is the exact build whose hash is printed on the page.

The page does not link to OneDrive any more. Every download button points at a
file in downloads/, so the site is self-contained. That also removes the reason
downloads kept failing: OneDrive quarantines .exe files and its share links
require sign-in.


PUBLISHING ON GITHUB PAGES (free, no bandwidth credits)

Why GitHub Pages: 100 MB per file, 1 GB per site, roughly 100 GB of downloads a
month, and no credit system. Netlify's free tier is credit-metered; at ~300 MB a
download of the Windows build costs 107 MB of it, so the site paused after about
45 downloads.

1. Create a free account at github.com, then a new PUBLIC repository named
   unhappy-little-adventure (any name works).
2. In the repo: Add file -> Upload files. Drag the CONTENTS of this site folder
   in (index.html must sit at the top level of the repo, not inside a subfolder).
   Wait for all ~35 files to finish, then Commit changes.
3. Repo Settings -> Pages -> Source: "Deploy from a branch", Branch: main,
   Folder: / (root). Save.
4. Wait about a minute. The site appears at
   https://YOUR-NAME.github.io/unhappy-little-adventure/
5. Custom domain: Settings -> Pages -> Custom domain, enter the domain, then add
   the CNAME records GitHub shows at your registrar. Tick "Enforce HTTPS" once the
   certificate is issued.

The web build has thread support disabled, so it does NOT need COOP/COEP
response headers. It runs on plain static hosting. That is why GitHub Pages works
here, with no server configuration at all.

A normal web host works too: copy this folder to the web root. Just check the
file-size limit first.


DISABLING THE OLD NETLIFY SITE

Deleting it does not touch anything here.
  1. Domain management: remove any custom domain first, otherwise the domain is
     left pointing at a site that no longer exists.
  2. Site configuration -> General -> scroll to Danger zone -> Delete site.
  3. Type the site name to confirm. The netlify.app address stops working.


MICROSOFT / SMARTSCREEN NOTES

  - Windows SmartScreen shows "Windows protected your PC" for an unsigned .exe.
    Only an Authenticode code-signing certificate from a Microsoft-trusted CA
    removes that prompt. Nothing on the site can; the page says so and documents
    the More info -> Run anyway path.
  - To build reputation faster, submit the exact file (the .exe from inside the
    zip) to https://www.microsoft.com/en-us/wdsi/filesubmission as a software
    developer, with its SHA-256.
  - Android will warn about apps from unknown developers. That is inherent to
    distributing outside the Play Store.
  - The APK is release-signed. Users must uninstall older debug-signed test
    builds first, because Android will not replace an app signed with a different
    key.


KEEPING IT UP TO DATE

After a new export:
  1. Replace the files in downloads/ (zip the desktop builds again) and delete
     the old ones.
  2. Regenerate downloads/SHA256SUMS.txt
  3. Update the hash and size printed under each button in index.html
  4. Update the hashes in GAME/BUILD-NOTES.txt

Get the current values with:
  Get-FileHash .\downloads\* -Algorithm SHA256


GAME STATUS

Test build, 25 playable stages; stages 26-50 are locked. Solo and same-computer
local co-op work everywhere. Direct-IP multiplayer is experimental and has no
matchmaking. Don't present it as a finished release.

REVIEWS (section 05)

The review wall is utterances (utterances.utterances.com style embed using
https://utteranc.es): free, no ads, no tracking, and it stores each review as a
GitHub issue in this repository. It needs a one-time app install:

  1. Open https://github.com/apps/utterances and click Install.
  2. Choose "Only select repositories" and pick unhappy-little-adventure-.
  3. Reload the site. Reviews start working immediately; the first one creates
     an issue automatically.

Until the app is installed the review box stays blank for visitors. If you would
rather not use GitHub logins, the fallback is email: every review link also
points at studiopixelguy@gmail.com.

To moderate: the reviews appear as issues in the repo's Issues tab. Close an
issue to hide that review from the page.

CONTACT (section 06)

Email and TikTok links are plain anchors in index.html. Search for
"studiopixelguy@gmail.com" and "@unhappylittleadventures" to change them.

BOOK (section 07)

The Amazon button points at https://www.amazon.com/dp/B0HSV1FWJ5. Change that
href to swap the listing. The cover image belongs at assets/book-cover.png and
is referenced from the .book-card block.
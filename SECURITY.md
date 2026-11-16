# Security Policy

Screenboard is a drawing board that runs entirely in your browser. It has no
accounts and no server of its own. Boards live on your device (in files you
save, in a folder you choose, and in your browser's storage), and live sessions
connect people's browsers directly to each other.

## Supported Versions

Screenboard doesn't publish numbered releases. The copy on GitHub Pages always
runs the latest code from the `main` branch, and installed copies update
themselves the next time they're opened online.

| Version                                          | Supported          |
| ------------------------------------------------ | ------------------ |
| Latest (GitHub Pages / `main` branch)            | :white_check_mark: |
| Older copies (downloaded HTML files, forks, installs that haven't updated) | :x: |

If you're reporting a problem, please check it on the live site first.

## Reporting a Vulnerability

**Please don't open a public issue for security problems.**

Report it privately through GitHub instead:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability**.
3. Describe what you found, how to reproduce it, and what someone could do
   with it. A sample `.screenboard` file or a short screen recording helps a lot.

What to expect:

- **Acknowledgement within 7 days.** This is a one-person hobby project, so
  replies aren't instant, but every report gets read.
- **Updates at least every 14 days** until the report is closed.
- **If it's accepted:** I'll work on a fix, aiming for 30 days or less for
  serious issues, and let you know when it's live. With your permission,
  you'll be credited in the fix's commit message.
- **If it's declined:** I'll explain why (for example, it's out of scope below,
  or it can't be reproduced), and you're welcome to follow up with more detail.

Please give me a reasonable chance to fix a problem before sharing it publicly.

## What's in scope

Things I especially want to hear about:

- A `.screenboard` file, library backup (`.screenboard-backup`), pasted content,
  dropped file or file shared from another app that runs code, reads data it
  shouldn't, or makes the app contact another website when opened.
- Anything a person in a live session can send that runs code on someone
  else's screen, gets around watch-only mode, pausing, pinned items or removal,
  or lets them draw after the host has made new links.
- Exported files (SVG, PDF, PNG, board files) that carry hidden scripts or
  personal data.
- Problems with how boards are kept in your browser's storage, in a library
  folder, or written back to a file you saved.
- A way around the content security policy or the library hash checks described
  under "Third-party code".

## How live sessions work (security model)

- **Links are the keys.** Anyone with the "Can draw" link can draw on the board,
  and anyone with the "View only" link can watch. Share them like you would a
  meeting link. The host can make new links at any time, which stops the old
  draw link from giving drawing rights.
- **The host is in charge.** Every change passes through the host's browser,
  which ignores changes from people who are only allowed to watch, and can
  remove people. The session ends when the host closes their board.
- **Direct connections.** Browsers connect to each other with WebRTC, which
  encrypts traffic between them. A free public matchmaking service
  ([PeerJS](https://peerjs.com)) introduces the browsers, and, on strict
  networks, may relay the already-encrypted traffic. A public Google server
  (stun.l.google.com) helps each browser find a direct route. These services
  can see connection details such as IP addresses and the random session ID,
  but not what's drawn.
- **Network check.** "Check my network" in the Share panel and Settings runs the
  same steps as a real session (loading the connection code, reaching the
  matchmaking server, and trying the direct and relayed routes) without sharing
  anything, and shows which of them your network blocks.
- **Nothing is stored online.** When a session ends, each person keeps their
  own copy of the board on their device. Nothing is kept on a server.

## Your library and files (what stays on your device)

- **The library.** Every board you work on is kept in this browser's storage
  (IndexedDB) on this device: the board itself, small preview pictures, the
  words on it (so search works), and a few earlier versions. None of it is
  uploaded. Turning off "Keep my boards in this browser" in Settings stops it.
  Boards in the trash are removed for good after 30 days.
- **Backups.** "Back up everything" downloads the whole library as one file to
  your device. Restoring a backup only reads the file you pick.
- **Saving to a file.** In browsers that support it, Ctrl+S writes back to the
  file you chose, and Screenboard remembers that one file so it can save there
  again. The browser asks before the first write.
- **Library folder.** If you choose a folder, Screenboard reads and writes
  `.screenboard` files in that folder only. If the folder is inside a sync
  service such as OneDrive or Google Drive, that service copies the files under
  its own terms. Screenboard itself still sends nothing.
- **Sharing to Screenboard.** On Android, a picture or PDF shared to the
  installed app is held in the browser's cache on your device until the app
  opens it, then removed.

## Things Screenboard asks the browser for

Each of these only happens when you use the feature, and the browser asks you
first where it normally would. Nothing below is sent anywhere by Screenboard.

- **Camera** for the camera bubble. The video stays on your screen. It is
  included in a recording only if you record while the bubble is showing.
- **Microphone** for recordings with sound.
- **A window or screen** for "Grab a window", which takes one still picture and
  then stops capturing straight away.
- **Clipboard** to copy a board or selection as a picture, and to paste.
- **Files and folders** as described above.
- **A separate small window** for presenter notes. Notes are saved in the board
  file, and are not sent to people in a live session.
- **Keeping the screen awake** while recording, presenting or in a session.

## Out of scope

- Availability of third-party services (the PeerJS matchmaking and relay
  servers, the CDNs that serve libraries, and any sync service you put a
  library folder in).
- People you've given a link to doing what the link allows, such as drawing
  something unwanted with a "Can draw" link. The host can switch them to watch
  only, erase their drawings or remove them.
- Flooding a live session you've been invited into with large amounts of
  drawing, or other denial-of-service within a session.
- Issues that need someone to already control your device or browser.
- Social engineering, or reports based only on automated scanner output.

## Third-party code

Screenboard loads a few libraries on demand from public CDNs: MathJax (math
rendering), jsPDF, JSZip and PDF.js (exporting, zipping and opening PDFs), all
from jsDelivr, and PeerJS (live sessions) from unpkg.

- **Pinned by hash.** Each library, including the PDF reader's background
  worker, is tied to the SHA-384 hash of the exact file Screenboard was tested
  with. If a CDN ever served something different, the browser refuses to run it
  and the feature reports that it couldn't load.
- **Content security policy.** The page only allows scripts from itself,
  jsDelivr and unpkg, and only allows network connections to those two CDNs and
  the PeerJS matchmaking server (0.peerjs.com). Plugins, forms posting to other
  sites and changed base addresses are blocked. Live-session traffic between
  browsers (WebRTC) is separate from this and is described above.

Vulnerabilities in those libraries should be reported to their own projects,
but let me know too if one affects Screenboard.

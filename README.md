# Missing person finder

A small web application for keeping missing and found person reports in one place: upload a photo and details, browse the list, search by name or location.

## What it does

- A form to upload a photo and details of a missing or found person.
- A list view of every record, with the photo and the details.
- Simple search by name or location.
- Server-side storage in a local database, so records survive a restart.

## How it is built

- HTML, CSS and JavaScript on the front end.
- A small Python server with a local database for storage.

This was an early learning project, kept public as a record of it.

## Limits

- No image matching or face recognition: it stores photos and shows them, and the README's own future-work list says image matching with OpenCV is not built.
- No accounts, no moderation and no production hardening.
- Records are local to the server it runs on.

## Source and licence

This repository is the public overview of the project: description and licence. The source code is private.

All rights reserved. No permission is granted to copy, modify, distribute, sublicense or reuse the project or the material here without prior written permission. See [LICENSE](LICENSE).

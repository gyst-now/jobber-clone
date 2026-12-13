# How the app should take pictures

Type: grilling
Status: resolved
Blocked by: 

## Question

Should Operators capture inside our own app's camera, note and voice screens, or should the app watch the phone's normal camera folder and file whatever appears there? Weigh friction for the Operator against control over metadata, Job guess timing and evidence integrity.

## Context

- [What signals the Job guess can use](03-job-guess-signals.md): the guess relies on a location fix taken at capture time with the app open. Watching the camera folder would have to work from the photo's own location data, or a fix taken later.
- [What makes a Capture usable as draw evidence](08-draw-evidence-requirements.md): evidence practice favors live in-app capture, hashed on the phone with the original never edited. Camera-roll files are weaker evidence, which counts against watching the camera folder.

## Answer

- **In-app capture only.** Photos are taken on the app's own camera screen, and each gets a fresh location fix, a Job guess and an on-phone hash at that moment. The phone's camera folder is not watched: that would mean after-the-fact location and hashing, and sweeping up personal photos.
- **Imports are allowed but marked.** A photo from a drone, another phone or the past can be imported and filed to a Job as an Imported Capture. It has no capture-time location or hash. The Office sees it, but needs to override a warning to give it an Evidence tag.
- **Fast entry.** The app opens straight onto the camera with the Job guess banner showing. It also has a lock-screen shortcut and a quick-settings tile.
- **Notes live on the same screen.** Voice and text notes are their own Captures, each hashed separately. A note can stand alone on the Job, or be a Linked note that describes one photo.
- **Video is out of the MVP**, and drone footage needs more thought later. Drone *stills* can already come in as Imported Captures.

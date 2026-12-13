# How the app should take pictures

Type: grilling
Status: claimed
Blocked by: 

## Question

Should Operators capture inside our own app's camera, note and voice screens, or should the app watch the phone's normal camera folder and file whatever appears there? Weigh friction for the Operator against control over metadata, Job guess timing and evidence integrity.

## Context

- [What signals the Job guess can use](03-job-guess-signals.md): the guess relies on a location fix taken at capture time with the app open. Watching the camera folder would have to work from the photo's own location data, or a fix taken later.
- [What makes a Capture usable as draw evidence](08-draw-evidence-requirements.md): evidence practice favors live in-app capture, hashed on the phone with the original never edited. Camera-roll files are weaker evidence, which counts against watching the camera folder.

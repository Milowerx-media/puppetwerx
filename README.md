# Puppetwerx

A browser app for building and performing 2D puppets, in the spirit of Adobe Character Animator, with a full set of drawing tools built in. Draw a character part by part or rig one straight from photos of a real puppet, then perform it live or animate it frame by frame.

Puppetwerx is one HTML file. It has no build step and no server, and your work is saved in your browser.

## What it does

**Draw**
- Eight brushes: ink pen, pencil, marker, paint, airbrush, watercolour, charcoal and calligraphy
- Eraser, smudge, fill, line, rectangle, ellipse, eyedropper and move
- Apple Pencil pressure, smoothing, mirror symmetry, onion skin, undo and redo
- Every body part is a symbol with its own frames, for hand poses, expressions and mouth shapes

**Rig**
- Auto-rig finds the joints where drawn parts overlap and builds the bone chain
- Arm and leg IK, so dragging a hand or foot poses the whole limb
- Soft bend: parts curve around each joint instead of hinging

**Photo puppets**
- Cut a puppet out of a photo with a loop, auto cut out, and Keep, Remove and Magic erase brushes
- Joints are found automatically and can be dragged into place
- The jaw opens for lip sync and eyelids blink, drawn over the photo
- Several views (front, 3/4, side, back) so the puppet can turn around. Missing sides can be mirrored

**Perform**
- The pointer steers the head and eyes; drag hands and feet with one or more fingers
- Triggers for wave, jump, nod, surprise, shrug, talk, turn around and spin
- Lip sync from an audio file or the microphone, and face tracking from the camera
- Record takes and export them as video with sound

**Animate**
- A timeline with a row for each part, plus Mouth, Blink and View rows
- Pose by dragging parts on the stage; each change sets a key on the current frame
- Tweens with ease in and ease out
- Symbols can Loop, Play once or show a Single frame, like Loopwerx
- Auto lip-sync from a soundtrack, and recorded takes can be turned into editable keys

## Running it

Open `index.html` in a browser. Safari on iPad, Chrome and Edge all work.

### On GitHub Pages

1. Put these files in the root of the repository.
2. On GitHub, open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute the app is live at `https://<your-user-name>.github.io/puppetwerx/`.

Camera face tracking and the live microphone need the app served over `https`, which GitHub Pages does. The face tracker loads from the jsDelivr and Google CDNs the first time you use it.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `bull.json` | Example photo puppet with four views. The app opens it the first time, and it's always available under **Project > Open the bull puppet** |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `CHANGELOG.md` | What changed in each version |

## Your work

Projects save automatically in the browser you use. To move a project to another device or keep a backup, use **Project > Save project file** and **Project > Open project file**.

## Version

The version number is next to the name in the top bar. See [CHANGELOG.md](CHANGELOG.md) for what changed.

## Licence

No licence has been chosen yet. Until one is added, the code can be viewed but not reused by others.

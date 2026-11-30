# Puppetwerx

A browser app for building and performing 2D puppets, in the spirit of Adobe Character Animator, with a full set of drawing tools built in. Draw a character part by part or rig one straight from photos of a real puppet, then perform it live or animate it frame by frame.

Puppetwerx is one HTML file. It has no build step and no server, and your work is saved in your browser.

## What it does

**Draw**
- Eight brushes: ink pen, pencil, marker, paint, airbrush, watercolour, charcoal and calligraphy
- Eraser, smudge, fill, line, rectangle, ellipse, eyedropper and move
- Apple Pencil pressure, smoothing, mirror symmetry, onion skin, undo and redo
- A layers palette beside the stage shows every part, with the one you are drawing on highlighted
- A bone guide shows the skeleton while you draw, so you can draw each part over its bone
- Every body part is a symbol with its own frames, for hand poses, expressions and mouth shapes

**Rig**
- Auto-rig finds the joints where drawn parts overlap and builds the bone chain
- Arm and leg IK, so dragging a hand or foot poses the whole limb
- Right-click the stage (press and hold on iPad) to add an extra bone anywhere, such as a tail, ears or a sword. It bends the drawing or photo around it and can swing in Perform
- Soft bend: parts curve around each joint instead of hinging
- Finger bones: press and drag from knuckle to fingertip to add small bones that bend each finger
- Copy one side of the rig to the other, extra bones included

**Photo puppets**
- Cut a puppet out of a photo with a loop, auto cut out, and Keep, Remove and Magic erase brushes
- Joints are found automatically and can be dragged into place
- The jaw opens for lip sync and eyelids blink, drawn over the photo. Lip dots around the upper lip, the line where the lips meet and the lower lip shape the moving parts to the real mouth
- Several views (front, 3/4, side, back) so the puppet can turn around. Missing sides can be mirrored

**Perform**
- The pointer steers the head and eyes; drag hands and feet with one or more fingers
- Triggers for wave, jump, nod, surprise, shrug, talk, turn around and spin
- Lip sync from an audio file or the microphone, with a Mouth shapes window for building phonemes and in-betweens
- Webcam tracking of your face and body: head, blinks, brows, gaze and mouth, plus arms, legs and lean
- Feet stay planted and flat, and the body leans from the ankles when you move sideways
- Hand and foot rings turn green when the camera is driving that limb
- A pose library: save body and hand poses and hold them live with Shift+1 to 9
- Record takes and export them as video with sound

**Animate**
- A timeline with a row for each part, plus Mouth, Blink and View rows
- Pose by dragging parts on the stage; each change sets a key on the current frame
- Tweens with ease in and ease out
- Tap a saved pose to key it on the current frame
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
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `CHANGELOG.md` | What changed in each version |

## Menus and saving

- **File:** New blank puppet, New from demo character, New puppet from a photo, Open, Save, Save as, Rename, Save a copy as file, Import image or audio, Export frame as PNG, Export video
- **Edit:** Undo, Redo, Clear selected part, Mirror limb, New or duplicate symbol frame, Add key, Delete key, Clear all keys
- **View:** switch between Draw, Photo, Rig, Animate and Perform, zoom, and onion skin and bone display
- **Help:** Keyboard shortcuts, What's new, About

Puppets you save with **Save** or **Save as** are kept in the browser you use, and **Open** lists them with a picture of each. The app also keeps your current work between visits, and asks before throwing away unsaved changes. To back up a puppet or move it to another device, use **File > Save a copy as file**, then **File > Open a project file** on the other device.

Shortcuts: Ctrl+S (Save), Ctrl+Shift+S (Save as), Ctrl+O (Open). On a Mac or iPad keyboard, use Command instead of Ctrl.

## Version

The version number is next to the name in the top bar. See [CHANGELOG.md](CHANGELOG.md) for what changed.

## Licence

No licence has been chosen yet. Until one is added, the code can be viewed but not reused by others.

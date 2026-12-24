# breath-hold-trainer-site

Public landing page for the Breath Hold Trainer app. App source code lives
in a private repo — this repo only contains the marketing/info page,
served via GitHub Pages.

`index.html` is the whole page: styles and script are inline, with no build
step. Type is Archivo (`assets/fonts`, SIL Open Font License). The CO₂/O₂ table
preview repeats the maths in the app's `co2_training_screen.dart` and
`o2_training_screen.dart`, so update both together. The release process adds
entries inside `<div class="updates-panel">`, so keep that markup as it is.

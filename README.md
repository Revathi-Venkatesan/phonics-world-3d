PHONICS WORLD 3D — iPad immersive PWA prototype

This is a web app intended to be installed from Safari using Add to Home Screen.
It is not an IPA/native App Store binary.

FULL-SCREEN:
- manifest uses display=standalone and display_override fullscreen.
- On iPad, install from Safari > Share > Add to Home Screen.
- Launch from the new Home Screen icon. iOS standalone mode hides Safari address and tab bars.
- iOS does not guarantee orientation lock or browser fullscreen API. Rotate iPad to landscape for the intended layout.

OFFLINE:
- Service worker caches app shell and artwork after first visit over HTTPS.
- It must be hosted on HTTPS (e.g. GitHub Pages) and opened once online before offline use.

AUDIO LIMITATION:
- This prototype currently uses iOS/browser speechSynthesis with an en-US voice for spoken phrases.
- Speech synthesis is not a professionally recorded phonics curriculum and isolated short-vowel phoneme playback is not yet supplied.
- For production, add licensed/recorded American English audio for letter names, isolated phonemes, words, and sentences. Do not treat TTS as phoneme-accurate.
- The generated artwork is an illustrative background, not an interactive 3D model. Character cards currently use emoji-style placeholders. We will replace these with licensed or custom animated 3D character assets in a later asset pass.

INSTALL:
1. Host the extracted folder at an HTTPS static host.
2. Open the site in Safari on iPad.
3. Share > Add to Home Screen.
4. Launch the Home Screen icon; it opens without Safari browser controls.
5. Visit once while online, then test Airplane Mode.

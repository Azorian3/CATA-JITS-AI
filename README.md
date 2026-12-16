# The AI Periodic Table

Open `index.html` in any browser. No install or internet needed (fonts load from Google Fonts when online).

## Presenting
- Click a square once: the definition pops up. Close it (button, Esc, or click outside).
- Click the same square again: "What is?" flips to the element, e.g. (Pr) Prompt.
- Click a revealed square: shows the definition with the answer.
- "Reveal all" / "Reset board" are above the board. The Presenter key at the bottom lists every definition.

## Preamble
The page opens with a preamble: an American flag photo (`assets/american-flag.webp`) and four opening
questions. Edit the questions in the `preamble-questions` list in the HTML. Clicking a question reveals
its answer (the `qa` block under it), which stays revealed until the page reloads. Below the questions, the AI
timeline (`assets/ai-timeline.png`) wipes in from left to right when you scroll to it. Below that, the LM/LLM equation video
(`assets/lm-llm-equation.mp4`) shows a blank gray screen until you click it to play.
Clicking "A quick history of LM Architectures" under the video reveals its four bullets. Below that, clicking
"What is a Large Language Model?" reveals its answer (the `qaLlm` block). Under it, an empty `preamble-media-slot`
leaves room for future images, then the LLM stack video (`assets/llm-stack-desert.mp4`) also stays blank gray until
clicked (any `<video class="click-video">` behaves this way). "Continue" scrolls to the hero video.

## Daily Doubles
Elements with `dd: true` in the `ELEMENTS` list are Daily Doubles (currently Verification and Agent Communication).
The first click flips the square to "DAILY DOUBLE" and plays `assets/daily-double.mp3`; the next clicks show the clue and
then the element as usual. To change the sound, replace that file or point `DAILY_DOUBLE_SOUND` in the script at another
audio file in `assets/` (set it to `""` to use a built-in chime).

## Supporting information
Between the game board and the Presenter key is a "Supporting information" section. Each red "SI" heading
(e.g. SI1) shows its image or video when clicked and hides it when clicked again. Add one by copying
a `si-item` block in the HTML and putting the file in `assets/`. An element's `cue` field (e.g. `cue: "*SI1"`) shows
a small marker after its clue so you know when to show it. SI2 holds text instead of media: four function-calling
step cards, where JSON inside `<code class="json">` is coloured automatically.

## Waiting screen
Click "Waiting screen" under the flag image or below the supporting information (or "Powered by Azorian3" in the footer) to show the full-screen
Azorian3 sponsor screen with QR code and contact details. It stays up until you click Close or press Esc.

## Hero video
The hero plays `hero.mp4`. To swap it, replace that file, or point
`const HERO_VIDEO` near the top of the script at another file.

## Editing content
All elements and definitions live in the `ELEMENTS` list in the script. Each element's `info` field is the red
supporting note shown under its definition in the Presenter key. The introduction notes (Piaget quote) sit in
the `key-notes` block in the HTML, just above the key grid.

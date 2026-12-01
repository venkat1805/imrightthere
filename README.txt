OPEN WHEN BOX — READY TO RUN

1. Keep this folder structure exactly as-is.
2. Open open-when-box.html in a browser.
3. The 10 voice notes are already connected in chronological order:

02-miss-home.mp3       = Open When You Miss Home
03-miss-me.mp3         = Open When You Miss Me
04-fighting.mp3        = Open When We're Fighting
05-doubt-yourself.mp3  = Open When You Doubt Yourself
06-tired.mp3           = Open When You're Tired
07-cant-sleep.mp3      = Open When You Can't Sleep
08-need-a-laugh.mp3    = Open When You Need a Laugh
09-overwhelmed.mp3     = Open When You're Overwhelmed
10-remember-us.mp3     = Open When You Want to Remember Us
11-need-my-voice.mp3   = Open When You Need My Voice

The second uploaded recording was an M4A; it has already been converted to MP3 for browser compatibility.

PHOTOS
The HTML expects your photos under assets/photos/. If you have not added them yet, the website will show its existing photo placeholders.

IMPORTANT FOR DEPLOYMENT
For local testing, opening the HTML directly should work for the audio files. If a browser blocks local audio in file:// mode, run a tiny local server from this folder instead, for example:

python3 -m http.server 8000

Then open http://localhost:8000/open-when-box.html

For GitHub Pages, upload the whole folder contents while preserving the same paths.

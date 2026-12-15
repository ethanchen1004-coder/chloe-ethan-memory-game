# Chloe & Ethan — 100-day memory game

A single-page, Polaroid-style memory wall with nine distinct mini-games. Completing all nine unlocks the 100-day letter and a personal video.

## Run locally

Open `index.html` in a modern browser. The video is stored as 26 binary parts under `photos/` and assembled in the browser after unlocking.

The 26 `photos/movie-part-XX.bin` files are segments of the original video. After all nine games, the page combines those segments in the browser and plays the video.

Put your .mp3 files in this folder.

1. Copy the song in here.
2. Rename it lowercase with hyphens, e.g. "maya-ma.mp3".
   No spaces, and no  #  ?  &  characters — they break the link.
3. Open index.html and add one line to the SONGS array near the
   top of the <script> block:

       { file: "songs/maya-ma.mp3", title: "Maya Ma", note: "2024" },

   "note" is optional — use it for a year, an album, or a venue.

The playlist plays in the order the songs appear in that array.

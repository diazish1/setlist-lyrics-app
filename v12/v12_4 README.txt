SETLIST LYRICS — iPad V12.4 (TEST BUILD)
========================================

This is an iPad-only update based on stable V12.3.

Changes:
1. Previous/Next navigates songs within SHELF when a Shelf song is opened.
   Songs opened from SET 1 / SET 2 / ENCORE still navigate the live set order.
2. While dragging a song by its handle, hold your finger near the top or
   bottom edge of a set/Shelf column: that column auto-scrolls continuously.
   Also supports desktop drag-and-drop in browsers that implement HTML DnD.
3. Smaller song names (14px) and line wrapping up to two lines on the iPad
   setlist cards; compact Move control gives titles more horizontal space.

Data safety:
- V12.3 HTML and its storage are NOT modified.
- V12.4 uses a new storage key. On the SAME website/origin, it can read your
  previous V12.3 data on first use; subsequent changes are separate.
- If opening a downloaded HTML file from a different location or site, use
  Export Backup on your stable app and Import Backup on V12.4.
- Export a fresh JSON backup before changing versions.
- Do not upload personal lyric-filled HTML to a public GitHub repository;
  the source contains your song data. Store the file privately.

Testing suggestions:
- Open first, middle, last Shelf songs; check Previous/Next stay within Shelf.
- Drag an item near the bottom of a long list; keep finger held and verify
  it scrolls. Try the top edge too. Drop and confirm the song order persists.
- Check long titles in both landscape and portrait on iPad.
- Export and import a JSON backup and reopen app to confirm data persists.

This build passed JavaScript parsing and headless Chromium interaction tests.
Actual Safari on iPad has not been tested here; V12.3 stays stable meanwhile.

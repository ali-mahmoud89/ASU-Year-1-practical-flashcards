# ASU Practical Flashcards — Ain Shams University

Combined pure-whiteout & active-recall flashcard website for:
- **Anatomy Practical:** Final Practical Revision 1 (`35` slides, `151` Qs) & Revision 2 (`25` slides, `106` Qs)
- **Histology Practical:** Isolated Specimens (`63` cards, `114` Qs across `L/M Slides`, `L/M Photos`, `E/M Photos`)

## How Progress Caching Works
- Every click on **Got It**, **Again**, or **Reset**, plus the student's active track, last viewed card (`uid`), mode, and study toggles are automatically saved to **both `localStorage` and `IndexedDB`** (`asu_anat_histo_cache_v2` / `asu_practical_cache_db`).
- Because saved progress and slide bookmarks are keyed by stable card `uid` (not array position), adding, editing, or reordering slides in future builds will preserve existing students' progress.
- **Backup / Restore** buttons in the sidebar let students export or restore a `.json` snapshot across devices.
- **Reset** uses a two-tap confirmation (`Reset` -> `Confirm?`) so students never wipe progress by accident.

## Making Changes Safely in the Future
You have two safe ways to update content without breaking the layout or counters:

1. **Quick edits directly in `APP_CONFIG` or `RAW_DECK` inside `index.html`:**
   - Edit labels/titles in `APP_CONFIG` at the top of `<script>`.
   - Add, remove, or edit cards/answers in `RAW_DECK`. All Hub cards, subject tabs, section filters, and question totals are computed dynamically at runtime.
2. **Adding extra cards cleanly via `custom_cards.json` + rebuild:**
   - Place a `custom_cards.json` array in this folder (`uid`, `subject`, `section`, `itemNum`, `title`, `width`, `height`, `boxes`, `image_file`), then run:
     ```powershell
     python build_combined_site.py
     ```
   - This regenerates both `index.html` and `C:\Users\User\Downloads\ASU_Anatomy_Histology_Flashcards.html`.

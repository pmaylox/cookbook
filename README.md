# My Cookbook — Alpha 0.2.4: branded launcher icon

**Red Dirt Code™ • Product #2**

## Alpha 0.2.4 — app icon update

- Official launcher art: selected **Concept 2**, combining the Red Dirt Code sunrise / curly braces and Cookbook lettering.
- Legacy square and circular icon sizes in `app/src/main/res/mipmap-*`.
- Android 8+ adaptive icon layers in `mipmap-anydpi-v26`, with a clay red background and safe-area centered foreground.
- The artwork source lives at `branding/cookbook-icon-concept-2.webp`.
- Native versionCode updated to 204, versionName to `0.2.4-alpha`.
- No changes to recipe, scan, backup, or photo storage behavior.
- **Device installation and visual check are still required.**


This update builds on the user's Alpha 0.2.2 photo-scanning app. The original uploaded Claude HTML is preserved unchanged as `archive/original-claude-upload.html`.

## What's new

- **Photo attachments:** Scanned recipe-card and cookbook-page photos are attached to the recipe when you press **Save recipe**, not merely used for OCR and discarded.
- **Organized Android copies:** After the recipe saves, Android 10+ code writes JPEG copies to the phone's **Pictures/MyCookbook/Photos** through the Android MediaStore API. Duplicate filenames are checked during backup restore. Older Android 8/9 versions fall back to an app-specific external pictures directory.
- **Compression:** Images are resized to at most 2,200 px on the longer side and converted to JPEG at 78% quality before being stored. This is intended for legibility and moderate storage, **not an archival lossless copy**. Preserve the original camera file for archival-quality images.
- **Recipe history:** Open a saved recipe to see the attached scan pages and download individual photo copies. Editing a recipe retains its existing photo references.
- **Multi-page capture:** Up to 8 recipe photos per recipe. You can remove a staged photo before saving.
- **Storage separation:** Text, favorites, and shopping data retain the existing `myCookbook.v1` localStorage key. Scanned compressed photos live in separate IndexedDB storage, reducing the risk of filling the small localStorage quota.
- **Full backups:** `Backup and restore` now exports a **full JSON backup including scanned photo bytes and their recipe associations**. Older version-1 text-only backups remain compatible. A damaged backup that refers to a missing photo is rejected before replacing existing recipe data. Full backups have a 24 MB limit.
- **Browser folder option:** On browsers that support the File System Access API, choose a directory under Backup and restore to save copies of **future** scans inside `MyCookbook/Photos`. Folder selection does not automatically persist between sessions. If unsupported, use a saved recipe's **Download photo** button.

## What happens on Android

1. Add recipe → Scan a recipe photo → Take photo / Choose photo.
2. Scan one or more pages, check the OCR text, and tap Auto-fill recipe fields.
3. Review and correct the form. Tap **Save recipe**.
4. The recipe links to the compressed images stored in the app's IndexedDB. Android separately writes a copy to **Pictures/MyCookbook/Photos** (on Android 10+). On failures, the recipe photo is still attached and an error appears; you can manually export it.
5. Open the recipe to view or download saved pages. In Backup and restore, export a **Full JSON backup with photos** before reinstalling or changing phones.

> **No automatic cloud sync.** OneDrive/Google Drive are only involved if you save the full backup into a cloud-backed folder with Android's file picker. Photos are not automatically synced or uploaded to cloud services.

## Device data and limitations

- The in-app photo collection and the user-visible Pictures folder are separate copies. A copied folder alone does not restore the cookbook's database; use the full JSON backup for that.
- Photos copied to Pictures remain in that folder even if you delete a recipe; the app does not automatically remove user-visible copies.
- Browser HTML launched from `file://` or a Downloads preview may lack working IndexedDB. Use a normal secure browser origin or the compiled Android app for real photo persistence.
- Android photo-folder writes, camera capture, MediaStore visibility and actual on-device ML Kit recognition are **not yet verified on a physical device**. The Android project is source code, not an APK.
- The original 180-entry catalog is unchanged and may contain original Gmail thread IDs. The catalog contains Gmail thread identifiers. The repository owner has explicitly chosen **public** visibility; never add credentials, personal backups, or private photos.

## Files

- `my-cookbook-alpha-0.2.3.html`: full browser HTML.
- `app/`, with Gradle config at repo root: native Android WebView container, ML Kit OCR integration and MediaStore photo copies. Android application ID stays `io.reddirtcode.cookbook`, version name `0.2.4-alpha`.
- `tests/`: existing browser regressions and new photo storage/restore integration suite.
- `TEST_RESULTS.md`: automated tests and remaining device validation.
- `archive/original-claude-upload.html`: exact original upload, unchanged.

## Build Android APK

Install Android Studio with Android SDK 36 and JDK 17, open the repository root, sync Gradle, then select **Build → Build APK(s)**. On success, the debug APK is `app/build/outputs/apk/debug/app-debug.apk`. Alternatively, copy this project into the GitHub repository and run the provided Actions workflow. Neither path was executed in this environment.

**Before installing on an existing device:** export the current cookbook's JSON backup. The same Android application ID is retained, but HTML/browser installations and APK installations do not automatically share data.


## Alpha 0.2.5: OCR auto-fill field mapping (Samsung regression)

- Fixes the actual issue where a recipe card **without explicit Ingredients and Directions headings** sent its measurements and instructions to Notes.
- Recognizes clear quantity-prefixed ingredient lines and common cooking instruction verbs even without headings.
- When Directions isn't printed, recognizes steps beginning with cooking actions after ingredient lines.
- Preserves unclassified text in Notes for review, rather than inventing information.
- Shows the recognized text alongside the editable form and counts mapped ingredients/steps.
- Flags suspicious OCR quantities such as `3 1/2-44 lb` for human review; **does not guess corrections**.
- Maintains the Concept 2 launcher artwork and Android app ID for in-place upgrades.
- Test against the original photographed card: OCR accuracy and actual on-device auto-fill still require physical Samsung verification. Export a full JSON backup before upgrading.

Browser source: `my-cookbook-alpha-0.2.5.html`, bundled Android asset: `app/src/main/assets/index.html`.

## Alpha 0.2.6: Import a recipe from its website link

- **Enter Link → Auto-fill from link** requests the public HTTPS recipe page and reads schema.org Recipe JSON-LD metadata to populate title, ingredients, ordered cooking steps, servings and preparation/cooking time when provided.
- The original website URL stays in **Source**. Every imported recipe opens in the editable review form before Save; users should verify measurements and temperatures.
- Android fetches only on explicit user action through a restricted native HTTPS downloader. The remote site is never loaded or executed inside the local app WebView. The app now needs Android INTERNET permission for link import.
- A site may reject automated requests or omit standardized recipe data. In that case the app says why and offers **Continue without import**, preserving the link for manual entry. The standalone browser copy works only when the site permits CORS, while Android uses its networking bridge.
- The existing database, JSON backup schema, photo scanning and attached recipe photos remain unchanged; app ID is retained for in-place upgrades.
- Test fixture coverage is in tests/link_import_node_test.cjs. **Android compilation and real website / phone testing still need to be confirmed.** Export a full backup before installing a new APK.
- VersionCode 206, versionName 0.2.6-alpha.

## Alpha 0.2.7: Ingredient lines on scanned cards

- Auto-fill recognizes abbreviated and compact measurements such as `1 C flour`, `1/2tsp salt`, and `3 T. butter`. Numbers, fractions, and units are kept as read, not converted.
- Numbered ingredients and clearly wrapped descriptions can be sorted separately from numbered cooking steps even without headings. Review uncertain scan text before saving.
- The camera and text-recognition engine, recipe storage, and backup format are unchanged. Crooked, obstructed, or hard-to-read handwriting can still require a clearer photo or manual correction.
- Android versionCode 207, versionName `0.2.7-alpha`. Export and verify a full backup before replacing an installed test build.

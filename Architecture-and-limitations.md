# Architecture and limitations

- A native OpenStation app window and dedicated desktop icon. The launcher defaults to the desktop; OpenStation manages running windows and user navigation preferences.
- Standard WordPress Posts REST API with WordPress's permissions and revisions.
- WordPress core block-editor, block-library and format-library packages from the host installation. Paragraphs, headings, lists, quotes, links, images, galleries and files serialize as standard WordPress blocks.
- OpenStation theme tokens drive surfaces, text, borders, accents, fonts and controls; theme changes apply through CSS.
- Undo/redo for body edits, image insertion and explicit AI changes.
- The actual WordPress Media Library dialog: browse, upload, attachment details, insert media and choose a featured image. Other files are inserted as core file blocks.
- Core featured-image, category, tag, slug and excerpt fields.
- Draft autosave; WordPress autosave revisions for text changes to published posts. Publishing and updating the public version require explicit review.
- Browser recovery and explicit external-edit conflict errors.
- Focus mode, responsive panels, accessible named dialogs and visible save/connection states.
- AI suggestions through a local Codex companion or the site's OpenStation AI provider. Suggestions never publish a post and are only applied explicitly.


## Current boundaries

Transmission uses WordPress’s standalone BlockEditorProvider and core formatting toolbar inside its own app shell. Existing block markup is parsed and serialized with core APIs. Block inserters, movers and block menus are hidden; the core formatting toolbar remains. Third-party blocks need their own editor scripts; use the regular WordPress editor for advanced plugin-specific layouts and controls. The writing canvas follows OpenStation’s appearance; it is not a pixel-perfect front-end theme preview.

The library currently shows the current author's latest 100 draft, pending and published posts. Selecting existing categories/tags is supported; creating terms, scheduling, revision comparison and site-rendered preview remain in the standard editor.

The pre-save modified timestamp check detects most conflicting edits, but is not an atomic collaboration lock. Published text changes use core autosaves; unpublished taxonomy/featured-image changes are held in browser recovery until Update. Recovery is plaintext local storage, isolated by site/user/post and offered for 24 hours. It is not a shared-device privacy boundary.

The local Codex app-server integration is experimental. It uses the pinned CLI in the companion package, disables configured external tools in that child process, and returns plain-text suggestions. Closing an editor prevents delivery but an already-started model request may finish and consume normal Codex usage.


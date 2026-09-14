# Design

Transmission keeps the document central. Posts open in a dismissible drawer, formatting appears in context, and AI opens as a small floating prompt beside a selected passage. The prompt does not become part of the saved post. Preset AI chips, block inserters, movers and block menus are omitted.

AI currently works on a whole selected paragraph or heading, rather than an arbitrary character range. Suggestions require explicit acceptance; stale suggestions cannot overwrite subsequent document changes.

OpenStation theme tokens control the interface palette. WordPress provides the block engine, formatting and media tools. This is a writing surface, not a pixel-perfect preview of the site's front-end theme.

## Research

The September 2026 design review considered contextual editing in [Ghost](https://ghost.org/help/using-the-editor/) and [Medium](https://help.medium.com/hc/en-us/articles/215194537-Using-the-story-editor), proposal review in [Notion](https://www.notion.com/help/notion-ai-faqs) and [Craft](https://support.craft.do/en/ai-assistant/editing), and [WordPress distraction-free writing](https://wordpress.org/documentation/article/distraction-free-mode/).

Image-generated design studies informed the document-first layout; the shipped interface uses real WordPress controls and OpenStation styling. This was a design review and functional testing process, not participant-based usability research.

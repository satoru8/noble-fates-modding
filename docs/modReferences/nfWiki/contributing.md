# Contributing

The bundled guides and translations are community-written. There are three ways to contribute, in order of easiest to most technical.

## In-Game Editor (easiest)

Open the wiki and use the buttons at the bottom:

- **New Page** opens a blank editor. Pick a title and a folder, for example `Guides`
- **Edit Page** opens the editor pre-filled with the source of the page you are viewing, ideal for corrections and improvements. Editing is limited to pages that ship with NFWiki itself, other mods' pages are theirs to maintain

The editor shows a live preview of exactly how the page will render as you type. Your work autosaves as a draft, so closing the window or even crashing the game loses nothing, reopening the editor picks up where you left off.

### Images

Open the images folder with the **Open images folder** button in the editor, drop your png or jpg files in there, and reference them in the page by plain file name, like `![frostcap cave](frostcap.png)`. The live preview renders them as you write. When you submit, the images pack into the submission automatically, and missing or misnamed files produce a readable error before anything is sent.

### Submitting

When the page looks right, add your name or contact plus any notes for the reviewer and hit **Submit**. The page is packaged and sent for review. Submissions are validated server-side and reviewed by hand, nothing goes live automatically. Once accepted, the page ships inside NFWiki itself for everyone.

A few things that make review fast:

- Follow the style of the existing guides, especially the `\n` spacer lines between sections
- Use `def:` links for game content rather than spelling out stats, generated pages stay accurate when the game updates, written numbers do not
- Keep images small and illustrative, they ship inside the mod for every player
- Say what you changed and why in the notes field, especially for edits

## GitLab

Fork [noble-fates-mods on GitLab](https://gitlab.com/satoru8/noble-fates-mods), edit the `.md` files under `Mods/NFWiki/Wiki/`, and open a merge request. This is the same content the in-game editor produces, so the [authoring reference](authoring.md) applies either way.

## Translations

Translations work the same way through any of these paths: copy any page to `PageName.YourLanguage.md` and translate the text. The exact suffix rules are in the [authoring reference](authoring.md#localization).

# Whale Desk

[简体中文](README.zh.md)

Created and maintained by **Xtsaixuexi**.

A nonofficial watercolor desk skin for DeepSeek Harness, derived from
[DIY Journal 1.14.1](https://github.com/Alphazerolan/diy-journal-skin).
Cream wood, mauve lettering and the community Whale-chan character keep the
native sidebar, conversation and workspace layout.

## Install and update

Skin manifest v2, version 1.1.4. Copy this whole directory to
`$DSH_HOME/skins/whale-desk` (default: `~/.dsh/skins/whale-desk`), then choose
Whale Desk in Settings > Skins. No build, Node.js or Python is needed to use it.
Back up personal edits first. After replacing an active skin's files, switch to
Official Default and then apply Whale Desk again. See the update caveat below;
this does not guarantee that the existing desktop window drops stale CSS.

Includes CSS, fonts and artwork only. No executable hooks. Pets are managed by
the separate DSH pet plugin; this package does not bundle pet animations.

## Fan work and usage

Whale Desk is an unofficial fan work for personal, non-commercial use only. It is unaffiliated with the DSH skin market repository and DeepSeek. Character rights remain with their respective creators, 上善 (original Whale-chan design) and ZipZipPipe (maid redesign). Contributor and maintainer Xtsaixuexi assumes copyright and compliance responsibility. The market repository provides distribution only.

## Changes in 1.1.4

Restores styling for notifications, permission dialogs, file icons and right sidebar tabs. Collapsing the sidebar hides its decorative layer. The selected session uses a gold paper plane. Other running sessions use blue planes. The planes stay still when reduced motion is enabled.

## Preview and validation

![Light desktop preview](preview/light.jpg)
![Dark desktop preview](preview/dark.jpg)

The two desktop previews use sample data. Browser regression tests cover the native tooltip label, the collapsed sidebar at 650 px, message action rows and settings illustrations. The responsive tests use dsh-web-all 0.4.28 styles and simulated pages.

The package includes two full WOFF2 fonts. The 13 inherited illustrations use WebP inside SVG frames at their original dimensions.

## Customize and credits

The companion source repository (public) contains
an offline editor, JSON configuration tools, a full manual and a component gallery.
Maintainers must sync `DESK-OVERRIDES.css` into `patches.css` after editing it.

Project code: [LICENSE](LICENSE). Artwork: [LICENSE-ARTWORK](LICENSE-ARTWORK).
Sources, character creators and font licenses: [NOTICE](NOTICE).
Per-image provenance and hashes: [ARTWORK.json](ARTWORK.json).
This is not an official DeepSeek theme or an Android/iOS app theme.

Update caveat: Skin Center 0.4.8 may retain old styles at the same path in an existing desktop window. Reapplying is not guaranteed to clear them. Reopen DSH after running tasks finish; original-path cold restart was tested successfully. If theme selection reverts, finish active tasks and restart normally; this is a recovery step, not a proven root-cause fix.

## Sources

| Material | Creator and source |
| --- | --- |
| Base styles and 13 retained illustrations | [Alphazerolan · DIY Journal 1.14.1](https://github.com/Alphazerolan/diy-journal-skin) |
| Original Whale-chan design | [上善](https://www.pixiv.net/users/62155430) |
| Maid redesign | [ZipZipPipe](https://www.pixiv.net/users/18604994) |
| Desk adaptation, home scene and watercolor vignette | Xtsaixuexi, with OpenAI image generation |

版权与合规责任由贡献者承担，本仓库仅作分发。

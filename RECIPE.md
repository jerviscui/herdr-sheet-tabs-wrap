# Sheet Tabs Wrap

A compact replacement for Herdr's built-in Sheet Tabs: tabs wrap into a second row when needed, then scroll vertically without moving the top-right controls.

![Sheet Tabs Wrap with two rows of demo tabs](preview.png)

## What you see

Tabs use their natural width, with titles capped at 170 px before accounting for icons and controls. Each row is 28 px tall. The selected tab has a compact rounded background. New Tab, Files, Changes, and window controls stay on the first row.

## How it behaves

The strip is 36 px tall for one row and 64 px for two. When there are more than two rows, scroll vertically over the list; selecting an out-of-view tab reveals its row. Clicking, double-clicking to rename, right-clicking, and dragging to reorder use the same interactions as Sheet Tabs.

## Install

1. Copy `mods/sheet-tabs-wrap/` into your Herdr home's `mods/` directory. Do not overwrite an unrelated mod.
2. Use a personal layout based on Herdr's `main`. If you're on the shipped `main`, duplicate it first with `herdr-app do layout.clone --name main --as main-wrap` rather than editing the shipped layout.
3. In the personal layout's block with ID `tabs`, change `content.mod` from `sheet-tabs` to `sheet-tabs-wrap` and set `size.px` to `36`. Keep the rest of the block and layout unchanged. No keybindings are required.
4. Run `herdr-app check <Herdr home>/mods/sheet-tabs-wrap`, then try the layout in Herdr. To restore the original, change the block's mod back to `sheet-tabs` and set its height to `46` (if needed, run `herdr-app do layout.resize --id tabs --px 46` with that layout active).

## Built from

Based on the [Sheet Tabs mod in Herdr App v0.1.20](https://github.com/herdrdev/herdr-app/tree/v0.1.20/defaults/mods/sheet-tabs). Uses Herdr's layout commands and bundled assets and panels; does not run external programs or make network requests. The package does not include a layout or other mods. See [LICENSE](LICENSE).

## Watch out

Automatic height changes require the block ID `tabs`. The Files/Changes and sidebar controls expect the same layout nodes as the shipped `main`. Verified with Herdr App 0.1.20 on Windows; compatibility with other versions or layouts has not been verified.

## Done when

Open enough tabs to wrap and overflow, select the last tab to reveal it, then close tabs until the strip returns to one row. The top-right controls should stay on the first row throughout.

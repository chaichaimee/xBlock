<div align="center">

<img src="https://www.nvaccess.org/files/nvda/documentation/userGuide/images/nvda.ico" alt="NVDA Logo" width="120">

# xBlock

Your text, organized and ready to paste, one shortcut away.

**author:** chai chaimee  
**url:** https://github.com/chaichaimee/xBlock

</div>

---

## Introduction

xBlock is a text snippet manager for NVDA. It lets you save reusable pieces of text, called "blocks," organize them into categories, and paste them into any window with a single command.

Instead of retyping the same email signatures, addresses, canned replies, or code snippets over and over, you store them once in xBlock and paste them instantly wherever your cursor happens to be, whether that's an email, a chat window, or a document.

Blocks can be pinned to keep your most-used snippets at the top of the list, reordered to match your workflow, and moved between categories as your collection grows.

---

### Hot Keys

> **Windows+F11**  
> Single Tap : Open the xBlock dialog to manage and paste text blocks

> [!NOTE]  
> This shortcut can be changed at any time. Open NVDA's Settings dialog, go to the "xBlock" category, and assign a different key combination in the "Shortcut to open xBlock" field.

---

## Features

### Categories and Text Blocks

Text is organized in a two-level structure: Categories, and Blocks within each category.

A default category called "All" is always present and cannot be renamed or deleted. You can create as many additional categories as you like, rename them, or delete them (as long as they are empty).

Each block has a name and a body of multi-line content. To add a block, select a category, type a name and content, and choose Add. To edit a block, select it from the list, choose Edit, make your changes, and choose Save.

### Pasting a Block

Select a block from the list and choose Paste, press Enter on it, or double-click it. Step by step, here is what happens:

1. The block's content is copied to the Windows clipboard, joining its lines with carriage return and line feed.
2. xBlock checks which window currently has focus (falling back to the foreground window if needed). If no valid window can be found, you'll see an error asking you to try again.
3. The xBlock dialog hides itself out of the way.
4. A short 50-millisecond pause lets the previous window regain focus, and xBlock then simulates a real Ctrl+V key press at the operating-system level, using low-level keyboard events rather than NVDA's own input simulation. This makes the paste behave exactly as if you had pressed Ctrl+V yourself.
5. If the simulated paste fails for any reason, a message box lets you know and suggests pasting manually with Ctrl+V.

### Pinning Blocks

Any block can be pinned or unpinned from the context menu. Pinned blocks always sort above unpinned ones in the list, so your most important snippets stay within easy reach even as your category fills up.

### Reordering Blocks

Use Move Up and Move Down (available in the block's context menu) to change a block's position within its own group of pinned or unpinned items. Each move swaps the block's position with its immediate neighbor in that same group; pinned blocks only reorder among other pinned blocks, and unpinned blocks only reorder among other unpinned blocks.

### Moving Blocks Between Categories

Choose Move to Category from the context menu (or the Move to Category button) to relocate a block to a different category. A dialog lists every other existing category to choose from. Once moved, the ordering in both the source and destination categories is automatically renormalized.

### Deleting Blocks and Categories

Blocks can be deleted from the context menu, the Delete button, or by pressing the Delete key while a block is selected; a confirmation prompt appears first.

Categories can be deleted the same way, but only if they are empty. The "All" category can never be deleted or renamed. Attempting to delete a category that still contains blocks shows an error asking you to move or delete its contents first.

### Editing Mode

Choosing Edit on a block loads its name and content into the input fields and switches the dialog into editing mode. While editing, the Paste, Delete, Move to Category, and Edit buttons are hidden, and a Cancel button appears. Choosing Save applies your changes; if you changed the block's category or renamed it, the block is moved or renamed accordingly. Choosing Cancel discards your changes and returns to the normal view.

### Automatic Configuration Migration

xBlock keeps your saved blocks safe across add-on updates. On startup, it checks for configuration files from older versions of the add-on in previous storage locations and automatically migrates them to the current standardized location.

During migration, xBlock also repairs the internal structure of your configuration if anything is missing: it ensures the "All" category exists, ensures every category has a "blocks" section, removes obsolete leftover data, and converts old block formats (including plain lists or single strings) into the current structured format that tracks content, pinned state, and order together.

### Configurable Shortcut

The keyboard shortcut used to open xBlock is not fixed. It can be reassigned from NVDA's Settings dialog, under the "xBlock" category, so it never conflicts with other software you use.

---

<div align="center">

## Support Me

If this tool has made your life easier, consider fueling the next update with a small donation.

[![Support me](https://img.shields.io/badge/Donate-Support%20Me-blue?style=for-the-badge&logo=stripe)](https://buy.stripe.com/dRm9AU1xQ3Ds22N6VK1VK01)

Your support means the world. Let's build something great together

---

© 2027 Chai Chaimee NVDA Add-on Released under GNU GPL

</div>
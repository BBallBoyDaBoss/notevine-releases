---
title: "Reference panel"
description: "Keep an image or a snapshot of the visible canvas in a small floating panel."
---
[Help](../index.md) &gt; Writing & Editing &gt; [The toolbar](../editor/toolbar/index.md)
{ .nv-crumbs }

# Reference panel

Keep an image or a snapshot of the visible canvas in a small floating panel.
{ .nv-summary }

## Open and position

Open the notebook menu, then choose Reference picture. Drag the header to move the panel. Drag its bottom-right corner to resize it. Collapse keeps the header visible. Expand restores its size. Close removes the panel from the screen. Notevine remembers the panel's position and size for the notebook. The panel stays inside the window.

![Floating reference panel showing a snapshot of the visible canvas.](../help-img/reference-panel.webp)

## Image reference

Choose Image, then Choose image to pick a file from device storage. Pinch to zoom. Drag inside the image to pan. The image pans on its own, separate from your notebook. Choose another image to replace it. Choose Remove reference image to clear it.

Notevine copies a bounded image into private reference storage. The original file is unchanged. The reference stays available after its picker link expires. Notevine accepts files up to 24 MiB. It decodes images to a longest edge of 2,048 pixels.

## Canvas reference

Choose Canvas, then Refresh canvas view. This is a read-only snapshot of the visible canvas. It has its own pan and zoom. Refresh it after drawing or moving around. It does not update by itself, and it does not redraw a whole large notebook.

Refresh waits for drawing to finish. If the view has more than 24 pages or 1,000 elements, zoom in and refresh. The snapshot's longest edge is at most 768 pixels. This keeps the reference from competing with handwriting.

## Content and exports

The panel stays on screen when you switch between Pages and Infinite Canvas. Reference images and panel settings are separate from notebook content. They do not appear in exports. To add an image to the notebook, use the image tool instead.

## Related topics

<div class="nv-related" markdown>

- [Brush library](../editor/brush-library.md)
- [Pages or infinite canvas](../editor/pages-vs-canvas.md)
- [Image and PDF import](../editor/image.md)

</div>

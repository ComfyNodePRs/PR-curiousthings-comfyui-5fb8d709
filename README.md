# Curious Things for ComfyUI

Nodes that connect [ComfyUI](https://www.comfy.org) to the apps from
[Curious Things](https://curiousthings.ai). They need nothing beyond what ComfyUI already has.

| App | Nodes |
|---|---|
| [Imagent](#imagent) | Send to Imagent Inbox |

## Installing

Search for **Curious Things** in ComfyUI Manager, or clone this repository into ComfyUI's
`custom_nodes` folder:

```
git clone https://github.com/curiousthingsinc/curiousthings-comfyui custom_nodes/curiousthings
```

Then restart ComfyUI.

## Imagent

[Imagent](https://curiousthings.ai/products/imagent) is a Windows app that analyzes and searches
your collections of images. **It is not released yet**, and its node does nothing useful without it.

**Send to Imagent Inbox** saves a graph's images to ComfyUI's output folder, the way Save Image does,
and sends them to the Inbox of a workspace in Imagent. You look them over in Imagent's Inbox and keep
the ones you want (Copy to Source). Keeping one copies it into one of the workspace's folders, where
Imagent analyzes it. The rest stay in ComfyUI's output folder.

You need Imagent on the same PC as ComfyUI, with **Command Line** turned on in its Settings › Beta
Features: the node runs Imagent's command line, `imagent-cli`.

Put the node (under **Curious Things › Imagent**) where you would put Save Image, and type the
workspace's name as Imagent shows it. Each run saves the images and sends them. The node then shows
how many reached the Inbox, how many were already in it, and how many are already images of the
workspace.

The images are always saved first, so a run is never lost. If Imagent can't take them, because the
command line is off, the workspace's name is wrong or Imagent isn't installed, the node says why, and
the files are still in ComfyUI's output folder.

If the node can't find `imagent-cli`, set the `IMAGENT_CLI` environment variable to the full path of
`imagent-cli.exe`, and restart ComfyUI.

Full documentation: <https://curiousthings.ai/products/imagent/docs/comfyui>

## Problems

Report them in [Issues](https://github.com/curiousthingsinc/curiousthings-comfyui/issues). The nodes
are developed alongside the apps, and each release is copied here, so a fix arrives in the next
release rather than as a merged pull request.

## Tests

The tests answer the nodes with a stand-in command line and canned replies, so they need neither
ComfyUI nor the apps:

```
uv run --no-project --with pytest python -m pytest
```

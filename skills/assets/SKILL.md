---
name: assets
description: 'Find, save, upload, rename, file in folders and remove saved assets.'
metadata:
  title: Assets Skill
---

# Assets

The asset library holds the business's saved images, videos and documents. A deliverable uses an asset by its id, so anything you want in a blog, email or social post has to be a saved asset first.

Search by name or description with search-assets when looking for a particular asset. list-assets browses by most recently updated and returns nextCursor for pagination; both narrow by media type or source. get-asset returns an asset's cdnUrl.

Save a public image, video or document with create-asset-from-url, from a URL you have verified. Give saved assets descriptive names and use the returned asset ids in deliverables. update-asset renames an asset or rewrites its description, and rm-asset removes it from the library.

Assets can be filed in folders. ls-assets lists a folder, or with deep everything under it; list-assets and search-assets take a folderPath to stay inside one. mkdir-asset creates a folder, mv-asset moves or renames an asset or a folder, and rm-asset removes one (a folder only with recursive). The create tools take a folderPath for the folder to file the asset under, which must already exist.

## Uploading a local file

To save a file from your own machine, call request-asset-upload, send the file's bytes to the URL it returns, then call confirm-asset-upload. For a file that is already online, create-asset-from-url is one call.

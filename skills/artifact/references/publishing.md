# Publish on Claude

Use this guide only when the user asks for a Claude Artifact. For a local draft, return the reviewed HTML.

## Bundle

- Check the [local bundle](page.md#delivery) before upload. Include at most 255 files.
- Start `index.html` with `<!DOCTYPE html>`. Set the viewport, a `<title>` matching the upload title and a safe `claude:search` description. Keep sensitive details out of metadata.
- Bundle images and scripts locally or inline them. Use system fonts.
- Avoid cross-origin requests, external iframes, form submissions, browser dialogs, printing and page-initiated downloads. Wrap storage access in `try/catch`. Make copyable text selectable if the clipboard fails.

## Upload

Use the available Claude Artifact tool. If unavailable, return the local bundle and flag that the upload is pending. Pass the absolute path to `index.html`, a title and an icon, and list every extra file explicitly. Omit the URL for a new page.

For updates, read the live version first and publish to the same URL against the version you reviewed. If it changed, reconcile and review again. Never force it.

Verify the returned version, access and warnings. Open the link in a signed-in browser. Check the visuals and assets at desktop and phone widths. Try the first and last controls. Make sure readers can scroll clear of Claude's floating buttons. Leave sharing alone unless asked. Report any checks you couldn’t complete.

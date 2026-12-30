# Publish on Claude

Publish the reviewed bundle unchanged as a private Claude Artifact by default. Keep new pages owner-only unless the user explicitly requests wider access. If the user asks for a local draft, return it without uploading.

## Bundle

- Check the [local bundle](page.md#delivery) before upload. Include at most 255 files.
- Start `index.html` with `<!DOCTYPE html>`. Set the viewport, a `<title>` matching the upload title and a safe `claude:search` description. Keep sensitive details out of metadata.
- Bundle images and scripts locally or inline them. Use system fonts.
- Avoid cross-origin requests, external iframes, form submissions, browser dialogs, printing and page-initiated downloads. Wrap storage access in `try/catch`. Make copyable text selectable if the clipboard fails.

## Upload

Use the `Artifact` tool in the current session or an authorized Claude Code session that can read the bundle. If neither has publishing access, return the reviewed local HTML and explain why it wasn't uploaded. Never substitute a public host.

Pass the absolute path to `index.html`, a title and an icon, and list every extra file explicitly. Omit the URL for a new page. Resolve upload errors before claiming success. If the result is uncertain, check for an existing upload before retrying.

For updates, read the live version first. Preserve its URL and sharing settings unless asked to change them. Publish against the version you reviewed. If it changed, reconcile and review again. Never force it.

Open the returned link in a signed-in browser. Reload and verify the version, audience and role. Check warnings, visuals and assets at desktop and phone widths. Try the first and last controls. Make sure readers can scroll clear of Claude's floating buttons. Return the verified `claude.ai/artifact` link and report any checks you couldn’t complete.

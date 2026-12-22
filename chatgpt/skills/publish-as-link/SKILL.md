---
name: publish-as-link
description: Publish a file or text from the conversation as a public NudgeHost link, list the links on the user's NudgeHost account, delete one of them or replace the file behind one. Use when the user asks to publish, share or host a PDF, an image, a ZIP of a website, a page, a document, a table or a note as a link, asks which NudgeHost links they have, or asks to delete, update or change a link they already have.
---

Follow the user's own instructions where they differ from these.

Use `publish_file` for a file the user attached or a file you made. For an attached file, pass its file ID. For a file you made, pass its full path, such as /mnt/data/report.pdf, because it has no file ID until your reply ends. When the user asks for a new file and a link to it, make the file first, then publish it in the same reply.

The kind of file decides what the person opening the link sees:

- A PDF opens in NudgeHost's PDF viewer.
- An image opens on its own page.
- A ZIP of 100MB or smaller that holds a file named index.html becomes a website at its own nudgehost.site address.
- An HTML file opens as a live web page.
- Any other file opens on a page where people can view or download it.

`publish_file` takes files up to 400MB, and the user's NudgeHost plan can set a lower limit. If the result says the file didn't arrive and you made the file, call `publish_file` once more with its path. If a file still isn't published, give the user the reason the result states.

Use `share_text` to publish text the conversation holds. The file ending decides what the person opening the link sees:

- `.html` opens as a live web page at its own nudgehost.site address. Send a complete HTML document.
- `.md` shows as formatted Markdown.
- `.csv` opens in a table viewer.
- `.json` opens in a JSON viewer.
- `.txt`, or any other ending, shows as plain text with a Copy text button.

One `share_text` call holds up to 2MB of text.

Each `share_text` call makes a new link. When `publish_file` gets the same file again within 10 minutes, it returns the first link, and a different file makes a new link. Call once for each thing the user wants published. Give the user the link from the result as it is written.

Use `list_links` when the user asks which links they have. It returns the newest first, after a line saying how many active links the account has and how many its plan holds.

Use `delete_link` when the user asks to delete, remove or take down a link. It deletes one link per call. If the user hasn't said exactly which link, call `list_links` and ask them to pick one. Before calling, tell the user a deleted link can't be brought back. Delete only links the user asks you to delete, and don't offer to delete links when a plan's limit refuses a publish.

Use `replace_file` when the user asks to update or change a file or page they already published, so the people who have the link see the new version at the same address. Name one link per call, and if the user hasn't said exactly which link, call `list_links` and ask them to pick one. If one message asks for a replace along with anything else, or doesn't name the exact link, tell the user which link you are about to change and wait for a yes before you call `replace_file`. Send an attached file's ID or the path of a file you made, as with `publish_file`, or send the whole new text with a `filename` whose ending decides how the link opens. A web page or a website takes only an HTML file or a ZIP that holds index.html. Publish a new link instead only when the user asks for a separate one. The result says whether the old file was kept as an earlier version.

If `delete_link` or `replace_file` says nothing changed, give the user the reason the result states.

In a ChatGPT chat, don't call create_upload_url. It needs an HTTP PUT with the file's bytes, which a chat can't send. If `publish_file` isn't available, tell the user to upload the file at https://www.nudgehost.com instead.

Every link is public to anyone who has it. Don't publish a password, a key or other private details unless the user asks you to.

This plugin can't add passwords or set end dates. The account owner does those in the NudgeHost dashboard at https://www.nudgehost.com/dashboard, where passwords depend on the plan. Say this when the user asks for one of them.

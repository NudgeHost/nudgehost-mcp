---
name: publish-as-link
description: Publish a file or text from the conversation as a public NudgeHost link, or list the links on the user's NudgeHost account. Use when the user asks to publish, share or host a PDF, an image, a ZIP of a website, a page, a document, a table or a note as a link, or asks which NudgeHost links they have.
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

Use `list_links` when the user asks which links they have. It returns the newest first.

In a ChatGPT chat, don't call create_upload_url. It needs an HTTP PUT with the file's bytes, which a chat can't send. If `publish_file` isn't available, tell the user to upload the file at https://www.nudgehost.com instead.

Every link is public to anyone who has it. Don't publish a password, a key or other private details unless the user asks you to.

This plugin can't delete links, add passwords or set end dates. The account owner does those in the NudgeHost dashboard at https://www.nudgehost.com/dashboard, where passwords depend on the plan. Say this when the user asks for one of them.

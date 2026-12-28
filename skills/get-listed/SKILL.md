---
name: get-listed
description: "Get an MCP ready for the ChatGPT and Claude directories. Use when the owner wants to submit, list or publish their MCP in a directory, or to change its listing words, logo, colours or reviewer tests."
---

1. If they have several MCPs and did not say which, call `list_mcps` and ask.
2. Call `see_listing`. Say in two or three sentences what is ready, what you can do with them, and what only they can do.
3. If much is empty, offer `fill_in_listing`. It drafts from their website and tools and keeps what they wrote.
4. Show new wording before you save it. After they agree, call `update_listing` with only the fields that change.
5. For the logo, ask for a public link to a square picture, or an SVG. Call `set_listing_icon` for each kind they want. Never draw a logo unless they ask.
6. Go through the reviewer tests one at a time. Change them with `save_listing_test`, writing the description and expected behaviour yourself from what the owner asked; leave `tools` out and the tool names the tools the listing's tests already use. Call `record_listing_test` when the owner says how a test went, taking their word for it, and never guess a result nobody reported.
7. Call `check_listing` and repeat from step 4 while steps marked for you remain.
8. For steps only the owner can do, give the page link from the answer, one step at a time, and wait for them.

The owner submits the listing on the directory's own page. Never say it was submitted or approved unless they tell you. Never ask for passwords, keys or codes in the chat.

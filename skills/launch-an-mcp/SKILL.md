---
name: launch-an-mcp
description: "Make a new MCP for a business and put it live, or change one and put the change live. Use when the owner wants assistants such as ChatGPT or Claude to do something new with their business."
---

1. Ask what customers should be able to do, if they did not say. One question is enough.
2. For a new MCP, agree a name and call `create_mcp`. For one they have, find it with `list_mcps`.
3. Call `ask_builder_agent` with what customers should get, in the owner's words. Building takes minutes, so say so.
4. Call `review_proposed_changes`. Pass on the builder's questions and explain a proposal in plain words. Approve or decline only after the owner decides.
5. If a system needs a key, call `set_key` and give the owner the link it returns. The key is typed there, never in the chat.
6. Call `build_and_test_draft` and read the result. If a test fails, tell the owner what failed and go back to step 3.
7. When the tests pass and the owner says yes, call `publish_mcp` and give them the link. Nothing is live until they confirm there.
8. Call `check_mcp_status` when they say they confirmed, and tell them whether it is running.

Do only what the owner asked for. If a tool says something is not allowed or not found, say that plainly and do not guess.

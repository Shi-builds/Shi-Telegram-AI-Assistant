# Shi — Telegram AI Assistant (n8n + OpenAI + SerpApi)

An automated Telegram assistant (`@shi_assistant_2026_bot`) built in **n8n** that combines per-chat conversational memory with live Google Search results.

## Architecture
- **Trigger:** `Telegram Trigger` (listens for incoming messages)
- **Agent:** `AI Agent` powered by `OpenAI Chat Model`
- **Memory:** `Simple Memory` keyed by `={{ $('Telegram Trigger').item.json.message.chat.id }}`
- **Search Tool:** `Google search in SerpApi` (`Google Search` / `Google Light` with `Search Query (q)` defined automatically by the agent)
- **Action:** `Telegram` (`Send a text message` replying with `={{ $json.output }}`)

## Key Engineering & Debugging Highlights
- **Webhook vs. Manual Execution:** Handled n8n's webhook constraint where test execution is blocked while a Telegram trigger workflow is published, verifying runs directly via live Telegram messages and the **Executions** log.
- **Parameter & Context-Window Troubleshooting:** Replaced a hardcoded search query (`Coffee`) with model-defined query generation (`$fromAI`), and resolved a `400` context-window error (`~162,789` tokens from verbose SerpApi JSON output) by limiting search result payload size / selecting an appropriate model and result mode.

## Daily Build Log
- **2026-12-07:** Configured `Shi` workflow in n8n, connected Simple Memory and SerpApi Google Search, debugged the `400` context-window overflow, and verified live Telegram replies.

## Visual Proof

[n8n Workflow.pdf](https://github.com/user-attachments/files/35979191/n8n.Workflow.pdf)

*Connected n8n workflow linking Telegram Trigger, AI Agent (OpenAI Chat Model, Simple Memory, SerpApi Google Search), and Telegram Send Message.*

[Telegram Assistant.pdf](https://github.com/user-attachments/files/35979303/Telegram.Assistant.pdf)

*Live interaction with `@shi_assistant_2026_bot` in Telegram.*

# Claude Code Skills

A collection of skills for [Claude Code](https://claude.com/claude-code) and other AI agents.

Created by [Peter Hartree](https://x.com/peterhartree) of [AI Wow](https://wow.pjh.is).

> ⚠️ **Note:** These are skills I've made for my own use. Some are very half-baked—shared for inspiration rather than as polished tools.

## Installation

Paste the GitHub URL into Claude Code, and ask it to install the skill.

## Available skills

### Productivity

| Skill | Description |
|-------|-------------|
| [ask-many-models](https://github.com/HartreeWorks/skill--ask-many-models) | Query multiple AI models in parallel and synthesise responses into unified analysis. Includes deep research mode (OpenAI, Gemini). |
| [best-of-n](https://github.com/HartreeWorks/skill--best-of-n) | Query each AI model N times with temperature variation, pick the best response per model, then synthesise across models. Includes brainstorm mode. |
| [botec](https://github.com/HartreeWorks/skill--botec) | Build back-of-the-envelope estimates with independent model drafts, sourced assumptions, sensitivity analysis and an interactive model. |
| [chief-of-staff](https://github.com/HartreeWorks/skill--chief-of-staff) | Daily briefings integrating calendar, week-plan priorities, email/WhatsApp triage, and agent activity, plus schedule refreshes and accountability recaps. |
| [commit-review](https://github.com/HartreeWorks/skill--commit-review) | Analyse uncommitted changes, group into logical changesets, and interactively commit each group. |
| [day-tracker](https://github.com/HartreeWorks/skill--day-tracker) | Screenshot-based time tracking with AI captions, a local timeline, and daily recaps. |
| [ensemble](https://github.com/HartreeWorks/skill--ensemble) | Get parallel critiques or designs from Codex, Claude, Grok and Gemini, run on your existing subscriptions |
| [fact-check](https://github.com/HartreeWorks/skill--fact-check) | Fact-checks a draft document, web page or Google Doc against its sources, producing a review page with every claim highlighted and its verbatim evidence on hover, a findings file, and optional suggested edits in the Google Doc. |
| [ofac-screen](https://github.com/HartreeWorks/skill--ofac-screen) | Screen payees against OFAC sanctions lists and save matching evidence for review. |
| [own-it](https://github.com/HartreeWorks/skill--own-it) | Plan, coach, and review high-autonomy AI projects with problem-framing gates, clear authority boundaries, drift checks, and post-project retros. |
| [pane](https://github.com/HartreeWorks/skill--pane) | Branch the current conversation into a fresh Claude/Codex session in a new Warp split pane, seeded with a handoff prompt; supports forking the current session. |
| [proofread](https://github.com/HartreeWorks/skill--proofread) | AI-powered proofreading using Gemini Flash for spelling, grammar, style, and clarity. |
| [proofread-gdoc](https://github.com/HartreeWorks/skill--proofread-gdoc) | Proof of concept: proofread a Google Doc and write the edits back as real tracked suggestions, each with an anchored comment explaining it. |
| [tab](https://github.com/HartreeWorks/skill--tab) | Branch the current conversation into a fresh Claude/Codex session in a new Warp tab (same window), seeded with a handoff prompt; supports forking the current session. Requires the pane skill. |
| [project-management](https://github.com/HartreeWorks/skill--project-management) | Manage projects with scaffolding, Google Docs integration, and memory. |
| [prototype](https://github.com/HartreeWorks/skill--prototype) | Build throwaway wireframes, logic demos and UI variants to answer a design question. |
| [retro](https://github.com/HartreeWorks/skill--retro) | Log complete Claude Code or Codex conversations for later retrospective analysis. |
| [rich-doc](https://github.com/HartreeWorks/skill--rich-doc) | Write briefings, primers and plans that lead with what the reader must decide or know, with diagrams, tables and screenshots. |
| [roughdraft](https://github.com/HartreeWorks/skill--roughdraft) | Open Markdown files in Roughdraft for review, process the resulting comments and suggested edits, and write CriticMarkup feedback. |
| [schedule-task](https://github.com/HartreeWorks/skill--schedule-task) | Manage macOS launchd LaunchAgents for scheduled command execution. |
| [send-email](https://github.com/HartreeWorks/skill--send-email) | Send emails via Gmail SMTP with preview and confirmation. Simple App Password auth - no API keys needed. |
| [second-opinion](https://github.com/HartreeWorks/skill--second-opinion) | Ask another AI model to critique the conversation you are having with your coding agent |
| [slack](https://github.com/HartreeWorks/skill--slack) | Read Slack links as whole threads, and search, digest, export and send messages across multiple workspaces. |
| [summarise-call](https://github.com/HartreeWorks/skill--summarise-call) | Summarise calls recorded in Granola or Fireflies into a structured summary and tidied transcript. |
| [toggl-report](https://github.com/HartreeWorks/skill--toggl-report) | Download Toggl PDF reports, fetch time entries as JSON, create entries, and list projects/workspaces. |
| [window](https://github.com/HartreeWorks/skill--window) | Branch the current conversation into a fresh Claude/Codex session in a new Warp window, seeded with a handoff prompt; supports forking the current session. Requires the pane skill. |

### AI Wow blog

| Skill | Description |
|-------|-------------|
| [ai-wow-blog-edit](https://github.com/HartreeWorks/skill--ai-wow-blog-edit) | Review blog posts for style and clarity using detailed writing guidelines and house style rules. |
| [ai-wow-blog-publish](https://github.com/HartreeWorks/skill--ai-wow-blog-publish) | Publish blog posts with validation, proofreading, link checking, and date management. |

### Content & Media

| Skill | Description |
|-------|-------------|
| [download-twitter-video](https://github.com/HartreeWorks/skill--download-twitter-video) | Download videos from Twitter/X posts using yt-dlp. |
| [gdoc-to-substack](https://github.com/HartreeWorks/skill--gdoc-to-substack) | Convert a Google Doc into a Substack draft post: native footnotes, uploaded images, and tables rendered as images. |
| [make-image](https://github.com/HartreeWorks/skill--make-image) | Generate, edit, and upscale images using Krea AI. |
| [transcribe-audio](https://github.com/HartreeWorks/skill--transcribe-audio) | Transcribe audio files using Parakeet MLX. |
| [transcribe-call](https://github.com/HartreeWorks/skill--transcribe-call) | Record and transcribe meetings/calls using local Parakeet MLX transcription. |
| [transcribe-twitter-video](https://github.com/HartreeWorks/skill--transcribe-twitter-video) | Download and transcribe audio from Twitter/X video posts. |
| [twitter](https://github.com/HartreeWorks/skill--twitter) | Read tweets, threads, and user timelines using the bird CLI. |
| [xurl](https://github.com/HartreeWorks/skill--xurl) | Research practitioner knowledge and use the authenticated X API to read, publish, and manage social actions. |
| [youtube-clip](https://github.com/HartreeWorks/skill--youtube-clip) | Chapter YouTube videos from their transcripts and cut tight clips of the useful material. |
| [youtube-download](https://github.com/HartreeWorks/skill--youtube-download) | Download videos and audio from YouTube using yt-dlp. |
| [youtube-transcribe](https://github.com/HartreeWorks/skill--youtube-transcribe) | Transcribe YouTube videos using Parakeet MLX. |

### Learning

| Skill | Description |
|-------|-------------|
| [french-tutor](https://github.com/HartreeWorks/skill--french-tutor) | French language tutor for translation, correction, and answering questions. |
| [lesswrong-and-ea-forum](https://github.com/HartreeWorks/claude-skill--lesswrong-and-ea-forum) | Read, search, and create draft posts on LessWrong and EA Forum. |
| [mochi-srs](https://github.com/HartreeWorks/skill--mochi-srs) | Create flashcards and run conversational spaced repetition reviews using Mochi. |

### Travel

| Skill | Description |
|-------|-------------|
| [find-airbnb](https://github.com/HartreeWorks/skill--find-airbnb) | Search Airbnb and rank listings against a taste profile built from your past stays, with a short rationale for each score. |
| [find-flights](https://github.com/HartreeWorks/skill--find-flights) | Search flexible-date flights across Google Flights and Skyscanner, rank them against your rules, and present them as a report with door-to-door times and a Book button that takes the booking up to payment. |
| [find-hotel](https://github.com/HartreeWorks/skill--find-hotel) | Find the hotel you would have picked yourself: start from your favourites, sweep Booking.com, grade room design and desk from photos, and drive a reservation up to the payment step. |
| [find-route](https://github.com/HartreeWorks/skill--find-route) | Get walking, cycling and public-transport times between two places from routing services instead of estimates. |
| [find-trains](https://github.com/HartreeWorks/skill--find-trains) | Search European rail options on Trainline, escalate to Deutsche Bahn for complex routings, and prepare a Trainline booking. |

### Security

| Skill | Description |
|-------|-------------|
| [audit-mac-app](https://github.com/HartreeWorks/skill--audit-mac-app) | Security audit macOS applications before granting sensitive permissions. |
| [opadd](https://github.com/HartreeWorks/skill--opadd) | Hand your agent a new API key without it entering the conversation: copy it, reply "copied", and it goes straight into 1Password. |
| [secure-mcp-install](https://github.com/HartreeWorks/skill--secure-mcp-install) | Security-focused workflow to audit and install MCP servers at pinned commits. |
| [watermark-id](https://github.com/HartreeWorks/skill--watermark-id) | Watermark copies of ID documents with recipient, purpose and date before your agent sends them, locally and with metadata stripped. |

### Claude Code Helpers

| Skill | Description |
|-------|-------------|
| [add-auto-update](https://github.com/HartreeWorks/skill--add-auto-update) | Add update checks to the skills you publish, so users are offered each release and their agent reviews the code changes before installing. |
| [chrome-extension-dev](https://github.com/HartreeWorks/skill--chrome-extension-dev) | Develop and test Chrome extensions using Claude in Chrome MCP tools with a reload-test-verify loop. |
| [save-conversation](https://github.com/HartreeWorks/skill--save-conversation) | Export Claude Code conversations to readable markdown files. |
| [save-for-later](https://github.com/HartreeWorks/skill--save-for-later) | Save conversations to a registry for later resumption, with session discovery and cleanup. |
| [share-command](https://github.com/HartreeWorks/skill--share-command) | Publish user-defined commands to the HartreeWorks/claude-commands repository. |
| [share-plugin](https://github.com/HartreeWorks/skill--share-plugin) | Publish plugins to the HartreeWorks plugins marketplace. |
| [share-scripts](https://github.com/HartreeWorks/skill--share-scripts) | Publish scripts from ~/.claude/scripts/ to the HartreeWorks/claude-scripts repository. |
| [share-skill](https://github.com/HartreeWorks/skill--share-skill) | Convert private skills into public GitHub repositories with security review. |
| [sync-skill-to-claude-desktop](https://github.com/HartreeWorks/skill--sync-skill-to-claude-desktop) | Upload Claude Code skills to claude.ai for use in Claude Desktop. |
| [update-skills](https://github.com/HartreeWorks/skill--update-skills) | Check for and apply updates to shared Claude Code skills. |
| [visual-review](https://github.com/HartreeWorks/skill--visual-review) | Structured visual QA for UI — a breakpoint/state screenshot matrix, alignment and measurement checklist, and coverage ledger for catching visual defects tests can't see. |

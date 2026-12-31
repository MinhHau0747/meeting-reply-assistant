# Changelog

[Install Meeting Reply Assistant](README.md#install-in-chrome) · [GitHub releases](https://github.com/MinhHau0747/meeting-reply-assistant/releases)

## [0.5.1](https://github.com/MinhHau0747/meeting-reply-assistant/releases/tag/v0.5.1) · 31 December 2026

- Try live captions on Teams web. The panel distinguishes waiting for a caption from actively reading one. Tab audio remains available.
- The optional Windows installer includes the compiled Claude CLI bridge. No local C# compilation is needed.
- Added a bilingual [EULA](EULA.md) with a rule on AI-assisted reproduction and preserved existing Apache and third-party rights.

Teams caption handling was tested using simulated calls. Live meeting layouts can vary.

## 0.5.0

- Create project libraries of prepared answers. Preview imports from DOCX, XLSX, TXT, Markdown, CSV or TSV. Hybrid mode shows a confident local match before AI suggestions.
- Prepare a single Claude CLI interview session on Windows with bridge v3. This optional action sends the full selected library to Claude. Pausing capture keeps the session available. Ending the interview closes it.
- Switch between a compact horizontal reply window and a portrait view with the full question and all replies. Fold either layout, adjust the text size and toggle translations.
- Improve narrow layouts, wrap long identifiers and keep your place when editing large libraries.
- Detect spoken interview prompts such as “Please introduce yourself” even without a question mark.

**Upgrade** — Reload the unpacked extension in place. Interview preparation requires Windows bridge v3. If prompted, close the side panel and run `claude-cli/cai-dat-claude-cli.cmd` from the new Chrome ZIP. API users can skip the bridge. [Usage guide](README.md#project-libraries) · [Tiếng Việt](README.md#tiếng-việt)

## 0.4.1

- Look for the blue and mint speech bubbles on the Chrome toolbar. Eight icon sizes cover 16 through 128 pixels, including common display scaling settings.
- The side panel and the standalone reply window now share the same icon. The browser smoke test checks the packaged icons.
- The bilingual guide includes a new animated banner, a quick download link and a demo with a reduced-motion alternative.

No new permissions or account setup. Existing installation folders can be updated in place.

## 0.4.0

- Pick up a question even when Slack displays someone else’s reply in the same update. Ignore older rows when scrolling back through an ordered transcript.
- Recognize more short English questions, including “Any blockers?” and “Any ETA for the fix” without a final question mark. Keep late punctuation with its original line.
- Use the other speaker’s current words for manual suggestions and avoid an extra request when the caption becomes final.
- Stop pending replies when switching modes. Ignore late results from an older audio session and release captured audio if startup fails.

The test suite covers 347 cases. Nine browser checks exercise an offline Slack fixture and simulated Gemini replies. These checks do not measure live recognition accuracy or provider latency.

## 0.3.0

Baseline snapshot with Slack Huddle captions, tab audio, a floating reply panel, Vietnamese translations and Claude API, Gemini or Claude CLI as reply sources.

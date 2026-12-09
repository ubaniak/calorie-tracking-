# Calorie and protein tracker

An AI assistant setup for logging what you eat and what you weigh. Tell it "for breakfast I had two eggs and toast" and it estimates protein, fat, carbs and calories, logs them to a Google Sheet, and tells you how your day is going against your calorie and protein goals. It works in Claude, ChatGPT, Gemini and most other chat assistants.

## Quick start: copy, paste, done

1. Copy the short prompt below (on GitHub, use the copy button in the box's top-right corner).
2. Paste it into a new chat in Claude, ChatGPT, Gemini, Copilot, Perplexity or any other assistant, and send it.
3. Answer the few setup questions it asks (your spreadsheet link, city, age, goals, lb or kg). If you don't have a spreadsheet yet, it will make one or walk you through it.
4. From then on, keep using that same chat and just tell it what you ate or what you weighed.

```text
Please act as my calorie and protein tracking assistant for the rest of this conversation. Read the instructions at https://raw.githubusercontent.com/ubaniak/calorie-tracking-/main/calorie-tracker/SKILL.md and follow them exactly, starting with the onboarding in Step 0 now.

If you can't read or write Google Sheets on this platform, tell me once, then keep the log here in the chat instead: after every meal show the item, its macros and today's running totals against my goals, and whenever I ask, give me the day's rows as CSV that I can paste into the Log tab of my sheet.
```

If your assistant says it can't open links, open [`calorie-tracker/SKILL.md`](calorie-tracker/SKILL.md), click **Raw**, copy everything, and paste it into the chat right after the prompt.

> **Google Sheets access is what decides how smooth this is.** Claude (with the Google Drive/Sheets connector), ChatGPT (with the Google Drive app on a plan that allows editing) and Gemini (with the Google Workspace / Sheets extension) can write to your sheet. Others will fall back to keeping the log in the chat and handing you CSV rows. Features and plan limits change often, so check your assistant's current settings.

## What you see after each meal

After logging, the assistant shows your day in a small highlighted box: your protein and calorie grades on top, then what you've had and what's left.

> **Protein grade: D · Calorie grade: D**  
> Protein: 88 g / 62 g left  
> Calories: 826 / 1,174 left

## Food database lookups (optional)

Before estimating, the assistant looks each food up and tells you which source it used. For restaurant and chain items like McDonald's it searches the web for the chain's official nutrition page (your country's site first). For everything else it tries two free nutrition databases, then a quick web search if they have no good match:

- **[Open Food Facts](https://world.openfoodfacts.org/)** for packaged and branded foods, by name or barcode. No key needed.
- **[USDA FoodData Central](https://fdc.nal.usda.gov/)** for generic foods like ground beef, eggs or rice. It works out of the box with the shared `DEMO_KEY`, which is limited to about 30 lookups an hour. For more, get a free personal key at [fdc.nal.usda.gov/api-key-signup](https://fdc.nal.usda.gov/api-key-signup) (it arrives by email in a minute) and give it to the assistant when it asks during setup, or say "my USDA API key is ...". On a shared or public chat, leave it out and stick with `DEMO_KEY`.

Lookups need an assistant that can fetch web pages or run code with internet access. In Claude, code execution may need `api.nal.usda.gov` and `world.openfoodfacts.org` allowed under **Settings > Capabilities**. If it can't reach them, it falls back to a web search, label values you give it, or its own estimate, so nothing breaks.

## Make it permanent (optional)

The quick start lives in one chat. If you'd rather have the tracker ready in every new chat, set it up once on your platform. In each case, "the instructions" means the contents of [`calorie-tracker/SKILL.md`](calorie-tracker/SKILL.md): open it, click **Raw**, and copy everything.

### Claude (claude.ai, desktop and mobile apps)

Best option: install it as a Skill.
1. Download this repository (green **Code** button, then **Download ZIP**), unzip it, then zip just the `calorie-tracker` folder.
2. In Claude, go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**, and choose that zip.
3. Make sure code execution is on (**Settings > Capabilities**, "Create and edit files"). On Team and Enterprise plans an owner may need to allow skills.
4. Connect Google Drive / Google Sheets under **Settings > Connectors** so Claude can write to your sheet.
5. Start a chat and say "I had oatmeal for breakfast". Claude picks up the skill on its own.

Alternative: create a **Project**, paste the instructions into the project's instructions, and log meals in chats inside that project.

### Claude Code

Copy the `calorie-tracker` folder into `~/.claude/skills/` (for all your projects) or `.claude/skills/` inside a project. Skills you upload on claude.ai also sync into Claude Code when you sign in with the same account. Run `/skills` to check it's listed. Claude Code needs a Google Sheets MCP server or connector to write to the sheet.

### ChatGPT

Option A, a Project (simplest): create a new **Project**, open its settings, paste the instructions into **Instructions**, and do all your logging in chats inside that project.

Option B, a Custom GPT (needs a paid plan to create): go to **Explore GPTs > Create > Configure**, paste the instructions into **Instructions**, name it "Calorie tracker", and save it as "Only me".

For the spreadsheet: connect the **Google Drive** app under **Settings > Apps** (called Connectors on some plans). Editing Sheets directly depends on your plan and workspace settings; if it can only read, ChatGPT will use the CSV fallback.

### Gemini

1. Open [gemini.google.com](https://gemini.google.com), go to **Gems > New Gem**.
2. Name it "Calorie tracker", paste the instructions into the **Instructions** box, and save.
3. Turn on the **Google Workspace** extension (it includes Sheets) under **Settings > Apps / Extensions**, so Gemini can read and edit your sheet.
4. Open the Gem from the sidebar whenever you want to log. Gems you make on the web also show up in the Gemini mobile app.

Sheets editing from the Gemini app is newer and has been web-first, so if it can't write, use the CSV fallback or Gemini's side panel inside Google Sheets.

### Microsoft Copilot

- **Microsoft 365 Copilot (work or school):** create an agent (**Create agent** in Copilot Chat, or Copilot Studio), paste the instructions into its **Instructions**, and use it for logging. Copilot works with Excel and OneDrive rather than Google Sheets, so either keep the log in an Excel workbook with the same tabs and columns, or use the CSV fallback.
- **Free Copilot app:** there's no saved-assistant feature, so use the quick start in one long chat with the CSV fallback.

### Perplexity

Create a **Space**, paste the instructions into the Space's **custom instructions**, and log meals in threads inside that Space. Perplexity can't edit Google Sheets, so it will keep the log in the chat and give you CSV rows.

### Other assistants (Grok, Meta AI, DeepSeek, Mistral Le Chat, local models and so on)

The quick start works anywhere: paste the block into a chat. If the assistant has a "custom instructions", "personas", "agents" or "projects" feature, paste the instructions there to make it permanent. Without Google Sheets access it uses the CSV fallback.

### Siri (iPhone, iPad, Mac)

Siri can't hold custom instructions, so it can't run this tracker by itself. On iOS 27 and later, Siri can hand requests off to a third-party assistant such as ChatGPT (look under **Settings > Apple Intelligence & Siri** for the extension options on your device), but those handoffs don't carry your Project, Custom GPT, Gem or Skill, so they won't know your goals or sheet.

The closest workaround is a voice shortcut that sends your meal to the assistant that already has the tracker set up:
1. Set the tracker up permanently in Claude, ChatGPT or Gemini (above).
2. In the **Shortcuts** app, make a new shortcut called "Log meal": add **Dictate Text**, then the assistant app's own action (for example ChatGPT's "Ask ChatGPT" or "Start conversation" action, or the equivalent action in the Claude or Gemini app) and pass it the dictated text. Where no action is offered, use **Open App** and paste it yourself.
3. Say "Hey Siri, log meal", then "two eggs and toast for breakfast".

Which actions each app offers changes between versions, so check what the app lists in Shortcuts. Because the handoff may start a fresh chat, the most reliable setup is Claude with the Skill installed, since the Skill applies in every chat.

### Google Assistant / Alexa

Neither can run custom instructions like these. On Android, Gemini has replaced Google Assistant on most phones, so use the Gemini Gem above and open it by voice.

## What's in this repo

- [`calorie-tracker/SKILL.md`](calorie-tracker/SKILL.md): the full instructions, in Claude's Skill format. They include the spreadsheet layout and every formula, so the assistant can build the sheet for you.
- The quick-start prompt above just points to `SKILL.md`, so changes to the skill take effect for new chats once they're on `main`.

Calorie and macro numbers are estimates and this is not medical advice.

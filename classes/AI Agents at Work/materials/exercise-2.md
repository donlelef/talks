# Exercise 2: software for one question

**Time:** 20 minutes · **In Claude desktop:** files, code execution, artifacts · **In ChatGPT desktop:** Work mode, Sites · **From the class:** `linkedin-stats.csv` (data)

## The problem

> I post on LinkedIn every week, but I don't know what works. Here are my stats: before Monday's editorial meeting, build me something to explore them.

**Done when:**
- the dashboard shows the data in at least three views;
- it has one feature you asked for;
- you checked one number by hand.

No skill this time. The point is *ephemeral software*: an app built in a chat for one question, used, and then thrown away (or kept, if it earns it). Try it on your own first. If you get stuck, follow the steps below.

## Step 1: bring the data

1. Start a new chat and attach `linkedin-stats.csv`: 60 made-up posts, one row each, with `date`, `time`, `format`, `topic`, `text`, `impressions`, `reactions`, `comments`, `reposts`, `clicks`.
2. Before asking for anything, ask: "What's in this file? Rows, dates, missing values." Claude runs code to read it.
3. Check the answer: 60 posts, 11 January to 26 October 2026, no missing values.
4. Your own posts? If you use Buffer, watch the demo: Settings › Connectors › Add custom connector, URL `https://mcp.buffer.com/mcp`.

**On ChatGPT:** in the desktop app, switch to **Work**, attach the file and ask the same question.

## Step 2: ask for the app

1. Describe what you want in your own words, for example: "Build me an interactive dashboard of these posts: what works by format, day and topic, with filters."
2. Open the steps: Claude writes and runs the code that computes the numbers and builds the page.
3. The dashboard opens as an artifact beside the chat. You wrote no code.

**On ChatGPT:** in Work, ask for a website, or type `@Sites` in your prompt. ChatGPT builds a private preview; that's all you need today. (Sites need Plus, Pro, Business or Enterprise.)

## Step 3: use it, change it

1. Try the filters. Does every view change?
2. Ask for one feature of your own: the best hour to post, a filter by topic, the five worst posts…
3. Ask it questions: "Why do carousels do better?", "Is Tuesday really the best day, with only five posts?"
4. Ask for three findings for Monday, each backed by a number from the dashboard.

**On ChatGPT:** ask for changes in the same chat; the preview updates.

## Step 4: check it, then let it go

1. Pick the engagement-rate tile and check it in a spreadsheet:
   engagement rate = (reactions + comments + reposts + clicks) ÷ impressions, summed over all posts (10,272 ÷ 228,854 = 4.5%).
2. Ask Claude how it computed that number. Does it match yours?
3. Decide: throw it away (it answered Monday's question; next month, ask again) or keep it and share it. Artifacts are private until you choose who can see them in Share.

**On ChatGPT:** deploy the Site only if you want a link; new Sites are private by default.

## For developers

Do the same in the Code tab of Claude desktop: ask Claude to build the dashboard as a small local web app in a new folder, run it, and add your feature there.

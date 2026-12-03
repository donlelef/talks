# Exercise 1: competitor research, as slides

**Time:** 20 minutes · **In Claude desktop:** projects, web search, code execution, skills · **In ChatGPT desktop:** Work mode, projects, skills

## The problem

> Our client wants to know who their three closest competitors are and how to stand out. Prepare a short deck for tomorrow's meeting, with a source for every claim.

Pick the client: a public company you know well, or one of these: Lavazza, Illy, Barilla, Fastweb, Iliad Italia, Satispay, Subito.it, Vinted Italia.

**Done when:**
- the deck (7–9 slides, .pptx) opens;
- every factual slide cites a source;
- you'd show it to the client as it is: clear, accurate, useful (no generic filler, no claim you can't defend);
- you rebuilt it with a skill you made.

Try it on your own first. If you get stuck, follow the steps below.

## Step 1: set up the workspace

1. Create a project for the client (Projects › New project).
2. Write short project instructions: who the client is, who the deck is for, the tone.
3. In the chat's "+" menu, tick Web search.

**On ChatGPT:** in the ChatGPT desktop app, switch to **Work** and do the same steps in a project.

## Step 2: prompt, watch, iterate

1. Start a new chat inside the project and ask for the deck in your own words: the client, the market, the 7–9-slide .pptx, a source for every claim. Stuck? Try:

   ```text
   Who are <client>'s three closest competitors in Italy, and how can it stand out? Make a 7–9-slide .pptx, a source for every claim.
   ```

2. Open the agent's steps as it works: which searches does it run, which pages does it read?
3. Watch how the file gets made: Claude writes a short program and runs it, and the program builds the .pptx. That's code execution.
4. Download the deck and open it. Not right? Ask for changes in the same chat ("shorter titles", "add a slide on pricing", "one source per slide"), two or three rounds.

**On ChatGPT:** send the same prompt in Work and ask for a PowerPoint (.pptx) file.

## Step 3: turn it into a skill

1. In the same chat, write: "Turn what we just did into a skill called competitor-brief, with the changes I asked for."
2. Answer Claude's questions: the steps, the format, what makes a brief good enough for the client.
3. Open the steps: Claude loads its `skill-creator` skill and writes a `SKILL.md`.
4. Save the skill. You'll find it in Customize › Skills.

**On ChatGPT:** ask the same in Work; it uses the built-in `@skill-creator` and asks you to install the skill. Skills are under Plugins › Skills. (Skills are officially on Business, Enterprise and Edu plans; if you don't have them, paste the skill's text into the project instructions.)

## Step 4: rerun and improve the skill

1. Start a new chat in the project: "Use the competitor-brief skill on <client>."
2. Open the steps: did it load your skill?
3. Open two of the sources it cites. Do they say what the slides say?
4. Ask Claude to update the skill (for example: "write the deck in Italian", "always add a pricing slide"), rerun it and compare the two decks.

**On ChatGPT:** type `@competitor-brief` in Work to call the skill.

Want a comparison? `materials/competitor-brief/SKILL.md` is a skill we wrote for the same task: what did yours do differently?

## Debrief (2 minutes)

- What did the agent do on its own?
- Where was it wrong, and how did you find out?
- What would you put in the skill next time?

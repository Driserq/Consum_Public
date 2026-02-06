# Consum

This project is a Habit Blueprint MVP that was designed to transform self-improvement content (like YouTube videos) into actionable habit blueprints.

## What It Does
The main idea was simple: instead of just watching videos about productivity or habits and adding them to a "Watch Later" pile, you could input your goals and the content you wanted to learn from. The app would then generate a personalized plan with:
- An overview of the key points.
- Common mistakes to avoid.
- A step-by-step guide to actually implementing the advice.

The goal was to help "high-agency operators" stop consuming content passively and start taking action.

## Tech Stack
For those interested in the code, here's what I used:
- **Frontend:** React 19 + Vite 7 (using Shadcn UI and Tailwind CSS)
- **Backend:** Fastify 5 (TypeScript)
- **Database:** Supabase (PostgreSQL)
- **AI:** Google Gemini 2.0 Flash Experimental (for analyzing transcripts and generating blueprints)

## Why It’s Retired
I built this as a web application, but I realized that for something like habit tracking and daily guidance, a mobile app makes much more sense. People need this kind of tool in their pocket, not just on their desktop. While the web version works, the accessibility wasn't quite right for the use case, so I decided to retire this version.

It was a fun project to build and a great way to explore integrating AI with real-world user goals, even if the form factor needs a rethink.

## Structure
- `consum-app/`: The main application code (frontend + backend).
- `consum-marketing/`: The Next.js landing page used to promote the project.
- `DOCS/`: Contains detailed documentation on the original plan, schema, and tech stack.

Feel free to poke around the code!

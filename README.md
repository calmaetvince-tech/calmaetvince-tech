# Alexios Tsakalis

I build AI tools for people who have never written a prompt. They say what they want in their own words, see the price, and get a video.

Until October 2025 I worked behind a bar in Rhodes, Greece. Everything on this page came after that.

**How I work:** AI coding agents, mainly Claude Code, write all my code. I decide what to build, write the instructions, run the database changes, set up the services, and test the result.

**I'm looking for an applied AI or product engineering role, remote.**

[LinkedIn](https://www.linkedin.com/in/alexios-tsakalis-795100276)

Most of my code is private, because it runs live products. The code of the voice tool and the game is public, and for the rest I show how it works.

## LittleWishFilms

*Co-founder and only developer · live since November 2026 · [visit the site](https://www.littlewishfilms.com/en)*

<img src="images/littlewishfilms-stories.gif" width="100%" alt="Five Santa stories on the LittleWishFilms site, each card playing its own clip: The Northern Lights, The Book, The Letter, Milk & Cookies and The Sleigh">

Personalised videos, in two ways. In the first, Santa says a child's name in one of five ready stories. The video is usually ready in a few minutes, and an email tells you when it is.

![Christmas 2026 partnership: €1 from every Santa Christmas video or pack goes to the organisation “The Smile of the Child”, until 7 January 2027](images/littlewishfilms-smile-of-the-child-2.jpg)

This Christmas, €1 from every Santa Christmas video or pack goes to the organisation “The Smile of the Child”, until 7 January 2027.

The other way is the Workshop. You say who the video is for and what they should hear, by typing or talking, and pick a hero or describe your own. You see a first picture, and the video comes after that.

![One real wish in the Workshop, start to finish: say it, see the plan, it paints, the first picture, it films, the video](images/littlewishfilms-workshop-steps.jpg)

<img src="images/littlewishfilms-workshop.gif" width="100%" alt="The same wish recorded on the live site: the chat, the plan, the first picture with live progress, the filming, and the finished video of a fox saying happy birthday to Lily">

The site runs in 7 languages and takes real payments. Every payment gets a tax receipt, issued through the provider Elorus and sent to the Greek tax authority.

![How it works: pick a story, give the name, see the price and press once, the video is made, watch and download. If it fails, the money goes back to your balance.](images/littlewishfilms-flow.png)

**The idea behind it:** nobody should pay by surprise. The button shows the price, and if the price changed in the meantime, the server refuses the order and charges nothing.

Built with Next.js, Supabase, Stripe and Claude.

## AI video studio for creators

*Developer in a small team · April to September 2026*

I built the creative agent. It interviews you about the video, builds the look, the cast and the set, and draws a storyboard. It was still behind a feature flag when I finished there, so it wasn't public.

A model from a different provider reviews the plan before filming, and two models check the result afterwards.

![How it works: interview, then look, cast and set, a second opinion from another model, you say yes, film and check](images/video-studio-flow.png)

**The idea behind it:** a misunderstanding is cheap before filming and expensive after it. So the agent says what it understood, and films only after you say yes.

I also built voice replacement with ElevenLabs Speech to Speech, which keeps the timing and emotion of the original.

**What broke, and what I changed:** in production, a step in my voice feature hung until the server stopped it. The refund never ran, and the video stayed stuck. I put a time limit on every step, so a hang now fails and gives the money back.

The code belongs to the team, so there are no screenshots here.

## ElevenLabs voice tool

*Public code · [see the repository](https://github.com/calmaetvince-tech/elevenlabs-voice-tool)*

![Terminal output: the tool prints the cost and refuses without --yes, then saves the audio and captions](images/voice-run.png)

A command-line tool that turns a script into narration, with captions timed to each word.

![How it works: read the script, check every word, show the cost, record, time the captions](images/voice-flow.png)

**The idea behind it:** a mistake in the script should cost nothing. Everything that can be checked is checked before the first paid request.

Built with Node and the ElevenLabs API, with no other packages.

## They Gave Me a Rocket

*Idea and direction · December 2026 · [play it](https://stickmanstartup.itch.io/they-gave-me-a-rocket) · [watch the trailer](https://www.youtube.com/watch?v=T4fu7Lsm0eE) · [see the code](https://github.com/calmaetvince-tech/they-gave-me-a-rocket)*

<img src="images/rocket-gallery-first.png" width="100%" alt="The gallery sorted by most liked: They Gave Me a Rocket is first with 44 likes">

<img src="images/rocket-gameplay.gif" width="100%" alt="Gameplay: a rocket hits police cars, the helicopter comes down, and a whole tower collapses">

A first-person game in a rainy neon city, in the browser. You have one rocket launcher, and the police go from one star to five.

**Made during OpenAI's 72-hour GPT-6.3 Astra challenge, on a regular ChatGPT subscription.** It took about 50 hours from the first idea to the submission, including the time I waited for my usage limit to reset.

It is the most liked of the 980 worlds in the [GPT-6.3 Astra Worlds gallery](https://gpt-6-3-astra-worlds.openai.chatgpt.site/gallery?sort=most), with 44 likes. The picture shows 852 because more worlds were added after voting closed.

**The idea behind it:** you should understand it in one second. I dropped two earlier ideas and went through 16 versions. Codex with GPT-6.3 Astra wrote the code. I directed it and checked every version.

Built with Three.js, Rapier and Vite.

## Command Center

*My own dashboard for all my projects · private*

A chat assistant answers questions from each project's live data. A coding agent prepares fixes, and I decide what goes in.

![How it works: ask for a fix, it investigates, I approve the plan, checks run, I merge](images/command-center-flow.png)

**The idea behind it:** the agent does the work and I make the two decisions, what to change and when to merge.

Built with Next.js, Supabase and the Claude Agent SDK. There is no screenshot because the screens show private project data.

## WinWin Rhodes

*Prototype booking site for trips and activities on Rhodes*

![The WinWin Rhodes home page: Discover and book the island, with photos of Lindos, Tsambika Beach and the Old Town](images/winwin.jpg)

A site for booking boat trips, dives and tours with local partners. It is still a demo: the listings are demo data and payments run in test mode. The interface is in 14 languages.

![How it works: choose a trip, pay, confirm, tell the partner, cancel or refund](images/winwin-flow.png)

**The idea behind it:** partners already keep a calendar, so the site works with it. Seats sold online appear in the partner's own Google Calendar.

Built with Next.js, Supabase, Stripe and next-intl.

## Stickman Startup

*YouTube and TikTok channel · [watch on YouTube](https://www.youtube.com/@StickmanStartup)*

<a href="https://www.youtube.com/watch?v=sbUwuY_Iw4A"><img src="images/stickman-ai-is-guessing.jpg" width="49%" alt="Thumbnail of How AI Works, episode 8: AI is guessing?!"></a>
<a href="https://www.youtube.com/watch?v=fuXiwNBHUrA"><img src="images/stickman-startup.jpg" width="49%" alt="Thumbnail of the episode GitHub or Vercel?"></a>

A channel that teaches beginners to build apps with AI.

![How it works: pick a topic, write the script, record the voice, animate, publish](images/stickman-flow.png)

**The idea behind it:** each scene is React code, so fixing a mistake is a code change and a new render.

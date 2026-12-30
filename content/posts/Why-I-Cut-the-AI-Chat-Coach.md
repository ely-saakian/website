---
title: Why I Cut the AI Chat Coach
date: 2027-01-05T17:00:00.000Z
description: "Gymento started with an AI coach you could chat with. Six weeks later I deleted it. Here's what a chat window gets wrong in the middle of a workout, where its jobs went, and what AI does in the app now."
series: Shipping with agents
coverImage: /images/blog/ai-chat-coach.jpg
coverAlt: "Scissors cutting the string that ties a blank speech bubble to a loaded barbell"
---

## Introduction

The first version of Gymento had a coach you could talk to. You could ask it for a workout, tell it your knee hurt, have it plan your week, or ask how your bench was going. It had 23 tools and its own evaluation suite.

In August I deleted all of it. The app is better without it.

The short reason is that **a chat window is the wrong interface between sets**. The longer reason is that almost everything the coach did well was already being done by ordinary code, and the chat was only the way in.

This post is about how I got there, what replaced the chat, and what AI does in Gymento now.

---

## 1. What the coach could do

The coach started in June as part of a web app. When I moved Gymento to a native iPhone app in July, the chat came along as its own tab.

It was more than a text box. When you asked for a workout, the reply was a card you could save. When you asked to replace an exercise, you got up to three alternatives, and tapping one made the swap. By the end there were 13 of these cards.

One rule held from early on: the coach could suggest changes to a live workout, but it never made them. You did that with a tap.

That rule turned out to matter more than the chat did.

---

## 2. A swap, with and without chat

Say you're halfway through a workout and the cable machine is taken. You have a minute or two of rest, your phone is in one hand, and you want a different exercise.

![Two ways to swap an exercise mid-workout. With the coach: open the Coach tab, type what you want and why, wait while a model reads the workout, wait while a second model call picks from a list, then tap one of up to three cards. Without it: tap Substitute in the exercise's menu, then pick from a list already filtered to the same muscles.](/images/blog/ai-chat-coach-swap.png)

With the coach, you left your workout and typed a sentence. The model called one tool to read your session and another to find alternatives. That second tool built a list of exercises that fit, and made another model call to choose from it. Then you tapped a card.

Without the coach, you open the exercise's menu, tap Substitute, and a list opens already filtered to the muscles you were training. You pick one.

Both paths end in the same tap, and that tap calls the same endpoint. When the coach was deleted, the endpoint stayed, and the app's own exercise picker uses it today.

Chat is good when you don't know what you want, or when you have time to explain it. In the middle of a workout you usually know exactly what you want, and typing is the slowest part.

---

## 3. The fixes kept landing in the code

I had an evaluation suite that ran the coach against the real model and scored the results. It found real problems, and the fixes followed a pattern:

- **Too many exercises.** Asked for a quick 30-minute session, the coach wrote one with 8 exercises. The prompt got a clearer limit, and then the code enforced it.
- **Too many sets.** A 45-minute workout came back with 19 sets. The prompt was told to aim lower, and it still went over. So the code started trimming the extra sets.
- **The wrong ID.** The model dropped a character while copying a long ID, so the swap failed. The code learned to find the closest match.

The code was guarding against made-up exercises from the start. The model could only choose from a list the server built, and every choice was checked against it.

A stronger model might have made fewer of these mistakes. But each time, asking the model to follow a rule wasn't enough, so the rule moved into code. After enough of those, the question isn't how to improve the prompt. It's what the model is still deciding.

---

## 4. Rules decide

On July 20, a week after the chat arrived on iPhone, I wrote down a new direction for the app. The main idea fits in one line:

> Rules decide, LLM narrates.

Every training decision would come from rules you can test: which weight, how many sets, when to back off. The same history always gives the same answer, and the app can tell you which rule it used. If a language model had any job, it was to explain those decisions.

The plan would replace the conversation as the center of the app, so the Coach tab would become a Plan tab.

I also wrote that dropping open-ended chat was deliberate. Anything people still needed would get its own place in the interface, or it would go. That was the useful part of the exercise, because it turned "remove the chat" into a list:

![Where the coach's jobs went. Build me a program became the Plan tab. Swap this exercise became the exercise picker. Change the order became drag to reorder. Remember I hate lunges became an exclusion list in Settings. Log my weight became the body weight log. Ask me anything was dropped.](/images/blog/ai-chat-coach-jobs.png)

Most of the coach's jobs turned out to be a button, a list or a setting. The one with no replacement was "ask me anything", and that was a real loss. You could no longer ask the app why it had you doing something. The app now has to say why on its own, next to the thing it changed.

---

## 5. Deleting it

Before removing the tab, I had every way into the chat listed. There were only three: the tab itself and two "Ask your coach" buttons.

One of those buttons was a problem. **The chat was the only way to create a training program.** Taking it out would leave the app with no way to start one.

I removed it anyway, on August 3, because I was the only person using the app. The Plan tab came next, and the backend stayed until the Plan tab could do the job. On August 9 the backend went too, in eight pull requests that removed about 46,000 lines, tests included. The iPhone side had already lost another 8,000.

![Timeline of the coach in 2026. June 25: the coach writes its first workout. July 13: chat arrives on iPhone. July 20: the new direction, rules decide. August 3: the Coach tab is removed. August 9: the backend is deleted, about 46,000 lines. September 26: the last model call is removed. October 6: your own AI app can connect.](/images/blog/ai-chat-coach-timeline.png)

---

## 6. What AI does in Gymento now

By late September one model call was left, a daily greeting that the app had already stopped asking for. I removed that too. Gymento now makes no AI calls of its own.

Ten days later AI came back, from the other direction. You can connect the assistant you already use, like Claude or ChatGPT, to your Gymento account. It can read your training, answer questions about it, and save a plan as a draft. It can't start a plan, change the one you're on, or set a weight.

That brings back the piece I'd lost. "Why am I stuck on bench?" is a good question for a chat, when you're on the couch and have time to read the answer. The assistant explains, and the rules still decide.

It's also the rule the coach had from early on. It can suggest, and you make the change.

---

## What I'd take from this

If you're adding a chat to your product, or wondering whether to keep one, these are the questions I'd ask:

1. **Where is the person when they use it?** Typing is fine at a desk. It's a lot to ask of someone holding a dumbbell.
2. **Do they already know what they want?** If they do, give them a button.
3. **Where do your fixes end up?** If every bad answer turns into a rule in code, the code is the product.
4. **What would you lose without it?** List every job the chat does and find each one a home. What's left over is what the chat is really for.

For Gymento, what was left over was the conversation about your training. People already have an app for that, so I connected to it.

---

_This is Part 1 of the Shipping with agents series._

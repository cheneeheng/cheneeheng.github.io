---
date: 2026-12-03
layout: ../../layouts/BlogPost.astro
title: Claude Code journal 3/N - default to using a powerful model
description: Why I default to the most powerful Claude model in Claude Code, where Sonnet and Haiku still fit, and the price I pay for using Opus every day.
banner: /assets/blog/claude-code-journal--default-to-powerful-model.svg
bannerMobile: /assets/blog/claude-code-journal--default-to-powerful-model-mobile.svg
bannerAlt: An open journal, with lines of writing on the left page and a list of four Claude models on the right page where Opus is lit up as the default
series: claude-code-journal
---

> Note: **Claude** is the LLM (AI model) that enables Claude Code to generate code/text and use tools.

> Note: **Content** in this post refers to the code or text that Claude Code works with.

In the [first post of this journal](/blog/claude-code-journal--the-beginnings) I talked about how one should "just use Opus" as the Claude model for Claude Code (CC from here on), as a more powerful model is able to write code that requires less clean up afterwards (lesson 6). Now at this point, you might be asking: where is the proof? Where is your benchmark? How did you measure it? Well... The bad news is: I do not have them for now. The good news is: I am working on evaluating the models and I shall report back once I have something concrete. So for this entry I shall talk from my experience about why using a powerful model (specifically within the Claude model lineup) is better.

## How I got here

When I first started using CC, I tended to use Sonnet only and occasionally Opus for checks due to token cost (or in the case of subscriptions: usage cost). Then I gradually transitioned to using Opus only, because I noticed that Sonnet really requires a lot more turns to get a task right and that it is costing too much of my time. And in the last few weeks, since I have the Max plan now, I have been using Fable a lot more too.

## Using powerful models is better because...

To simplify the discussion here I would put the 4 Claude models into just 2 bins, powerful models (Opus and Fable) and less powerful models (Sonnet and Haiku). **Using a powerful model is better because it makes fewer mistakes.** Making fewer mistakes generally means that it writes less faulty content and performs tasks that better align with your intent. I think anyone who has worked with Claude models before can attest to this.

The powerful model is able to capture nuances in the content better, allowing it to understand what the overall content is about rather than just what the individual components are doing. This allows it to make in depth analysis, identify subtle mistakes, and write tests that capture behaviors rather than just testing syntax correctness.

So why don't we just use a powerful model all the time? Cost! Duh! A powerful model costs more per token compared to the less powerful ones. Now does this mean that the choice of model depends on the available budget that one has? Not necessarily. You can choose to pay more upfront to have a powerful model generate content that works in one shot, or you can choose to use a less powerful model that requires a few rounds to get it working. The latter choice may cost less in terms of token cost, but **each round costs your time and attention**.

So the question becomes, **how much do you value your time?** I value my time and thus using a powerful model is worth it for me, especially since I have a subscription and do not pay API costs. However, in my opinion, there is still a place for the less powerful models. After all, they are still being offered by the model provider, which means they see value in them. Read on to find out more about this! =D

## Opus vs Fable

Opus and Fable are the 2 powerful Claude models that perform the best in almost all of the benchmarks that you can get your hands on. But if you were to use them yourself for a period of time, the differences between them are quite distinct. Here are the main findings from using both:

Fable:

- responses are concise and straight to the point. It is almost like a well written memo that anyone can understand.
- understands the content better and is able to identify which parts of the content get affected if we change one of them.
- able to perform in depth analysis of the content, even with low effort (probably because of the previous point).

Opus:

- responses are prose, include a lot of assumptions and can include info that is "out of place". You really need to follow the session as well as the content (e.g., codebase) that the model is working on, or else you will end up asking it to explain XYZ again and again.
- understands the content well and is able to identify most of the parts of the content that get affected if we change one of them.
- requires a few rounds of analyzing the content to reach the same level of analysis as Fable.

Besides these findings, from my experience, I do not notice much difference in terms of content quality and the speed at which tasks are being completed. This, combined with the differences I mentioned above, means that **using Fable is more of a "convenience"**, since it arrives at the intended result with fewer turns. But Fable eats up my usage limit faster, and if both give relatively the same quality but one is more expensive (uses more tokens), then of course I choose the one that uses fewer tokens. Why not pay for the time I save, like I argued above? Because even with my subscription, only 50% of my usage can go to Fable, and Fable burns tokens at an extremely fast rate. It reaches a point where cost is becoming an issue. That is why for me, **Opus is mainly my daily go-to model**.

But disclaimer: I do not work with large repositories, only ones that one would consider as a side project. So perhaps I might see the difference once I start working with large repositories. If that is the case, I shall report back my findings!

## Opus vs Sonnet

Compared to Opus, Sonnet is a Claude model that Anthropic markets as being the "everyday" model that you should use on a daily basis. To be frank, I actually agree on this, but this only applies if you use Claude in chat mode. Sonnet is able to answer your questions and look things up online if there is a knowledge gap. But for CC, I find that Sonnet is a good choice under certain circumstances and definitely not an "everyday" model:

Opus:

- performs tasks well, even with vague instructions.
- understands the intent of a request and will push back if there are conflicting instructions or instructions that will lead to an error.
- is proactive and will perform additional tasks that contribute to achieving the intent of a request.
- content quality is top notch.
- able to perform analysis that provides useful insights that one can act on.

Sonnet:

- performs tasks well only when the instructions are explicit.
- tends to follow the instructions to the letter and does not push back even if there are conflicting instructions or instructions that will lead to an error.
- is less proactive and only performs tasks that are requested.
- content quality depends on the instructions provided.
- tends to perform "surface" level analysis that does not provide any useful insights to act on, usually just a "summary of the current status" kind of analysis.

For the push back, I remember many incidents where Opus said something like: ok, you want this? But you decided against it last time according to the commit history.

Based on the points I listed, I think you can see that there is nothing "wrong" with Sonnet, but rather "the way" it is used is very different. **Sonnet is intended to be used as a "copilot"** where you are working together with it on a task, while **Opus is more suited for situations where you delegate a task** and let it do it independently.

So does this mean that model choice depends on the situation and that I am already disagreeing with my own statement: using a powerful model is better? No. Remember, I said "is better" and not "only". In the first post I said "always", and I would now put it as **"by default"**. Unless our daily work is 100% repetitive and the same, we usually do not have exact instructions to tell Claude what to do. There is always this initial "exploration" phase to understand the task and then do it. In such cases, **Opus almost always wins because it does not rely on explicit instructions only**. Sure, you can iterate over the task with Sonnet and probably achieve the same results. But that is going to cost you a few iteration rounds. Is that worth your time?

## Opus vs Haiku

And now we are down to the smallest and the least powerful Claude model: Haiku. It recently got a bump to version 5.5 (Oct. 2026) which makes it way more capable compared to version 4.5 when used in CC. It is now able to use tools and invoke skills much more frequently in the right context and without error. And being the smallest model, I argue that it does not make sense to compare it with a powerful model like Opus. But similar to Sonnet, there are cases where using Haiku makes sense:

- renaming X or moving X to a new location
- changing configs
- going through a checklist

These cases for me are **not tasks but rather mere actions** that the model needs to take, which Haiku can do a good job of. These cases don't happen often, but they do occur. And when they do occur, using Opus definitely looks like overkill.

For me these cases almost always happen during a session with Opus, and starting a new Haiku session just for that can break the flow, because you need to start the Haiku session, monitor that it does the task, return back to the Opus session and report what has happened. These extra steps for me are not worth it most of the time. An exception would be a planner-worker or an orchestration session, where new workers are spawned constantly and we can just spawn a new Haiku session easily for the one-off task.

## The price of using a powerful model

However, after using primarily Opus for a while now (1-2 months), I realised that **there is a price to pay** for this "convenience" that I get from Opus over Sonnet:

- Opus is able to provide very convincing arguments that can sometimes **cause me to deviate from the original goal**. This is bad because I should be in control and not Opus.
- Opus will always find mistakes when asked. This is probably a side effect of the way it is post-trained to follow user instructions or intent more closely, which in this case is to find mistakes when asked. This means that if I keep asking for a review, **the review rounds never end**.
- Opus is able to generate working content **way faster than I can digest it**. Again this can be bad, because I should know what I am doing, right?

So what do I do about it? For the first one, I **keep a PRD (product requirements document) file and create plans first** before implementation. And during implementation I am rigid and **do not deviate from the plan and the PRD**. For the second one, I **stop the review rounds when the findings do not affect the functionality** at all and are mostly formalities or aesthetics. For the third one, I am not sure yet. For now it is mainly random checks on the content plus running the code myself, so **this is still an open question for me**.

So where do things stand? Opus is still my daily go-to model, and I am still working on evaluating the models. At the end of the day, I believe that **with enough discipline and understanding of how models work, one can still be in charge** no matter how powerful the models become!

---
layout: blog_post
title: "What Do You Actually Want? Research Taste in the Age of Agents"
date: 2026-12-12
permalink: /blog/what-do-you-actually-want-research-taste-in-the-age-of-agents/
summary: "Tracing eighty years of programming abstractions—from machine code to AI agents—to explore what research taste actually means: identifying an ambitious problem that matters, forming a vision of a good solution, and relentlessly asking why."
---

**TL;DR:** I believe research taste starts with identifying a big problem, one that cannot be solved anytime soon, believing that it matters, and having a vision of what a good solution should look like. This vision guides your judgment of what is important and what is not.

How do you develop research taste? My approach is to keep asking why. Why does this problem matter? Why might this solution be good? Keep digging into the assumptions behind your answers.

These questions can be uncomfortable because you will often find that you don't know how to answer them. It takes some courage, but keep asking. Then experiment and test your assumptions. Your research taste will gradually take shape through this process.

I am still going through this process myself.

**Hot take: The preamble to the U.S. Constitution is essentially a system prompt for a gigantic multi-agent system.**

To explain why, let me take a detour through the history of programming languages.

## Why Does Research Taste Matter?

The rapid development of AI agents has brought an equally rapid spread of anxiety. As execution becomes cheaper, almost everyone seems to offer the same advice: develop better research taste.

But what exactly is research taste? And how do you develop it?

I have written about research taste before. My previous understanding was that your research taste is reflected in the problems you care about and what you consider valuable. But I always felt that this definition was not concrete enough, and I didn't know how to take it further.

Something clicked today.

To understand why research taste matters, I want to revisit the history of programming.

## A Brief (Actually, Quite Long) History of Abstraction

The history of programming languages since the 1940s can be seen as a continuous process of handing implementation details over to machines and moving human thinking to higher levels of abstraction.

### From Machine Code to Mathematical Expressions

In the early days of computing, programmers worked directly with machine instructions. Think strings of zeros and ones. You had to understand CPU instructions, registers, memory addresses, and their binary representations.

Imagine asking a carbon-based life form to think like a silicon-based machine.

So we developed assembly languages. Binary instructions were replaced with symbols that humans could understand. This made programs more readable, although programmers still had to think in terms of machine operations.

Then came high-level programming languages. FORTRAN, released in 1957, allowed scientists to describe computations using expressions much closer to mathematical notation.

To appreciate the difference, consider a simple calculation. In assembly, using modern x86 syntax for illustration, it looks something like this:

```asm
MOV EAX, [a]
ADD EAX, [b]
MOV [c], EAX
```

With a high-level language, you can finally write:

```python
c = a + b
```

What a leap!

Scientists could now express their problems directly without becoming experts in machine instructions. Imagine being a programmer who had spent the previous decade mastering machine code. You suddenly had some catching up to do.

Sound familiar?

### From Instructions to Functions and Objects

During the 1960s and 1970s, structured programming gained momentum.

In 1968, Edsger Dijkstra published his famous *Go To Statement Considered Harmful*. It is amusing to think that something we largely take for granted today was once the subject of a major programming debate.

Structured programming emphasized loops, conditional branches, functions, and hierarchical organization. Functions became units of computation that programmers could reason about independently.

You could hide implementation details inside a function and focus on algorithm design.

But as software grew larger, another problem emerged: dependencies between functions and data became increasingly difficult to manage.

A function could encapsulate a computation while still depending on shared states scattered throughout the program.

Object-oriented programming offered another level of abstraction. The basic unit of thinking became an entity with its own state and behavior.

Consider a battery. Instead of separately managing its state of charge, capacity, efficiency, and charging functions, you could simply write:

```python
battery.charge(10)
battery.discharge(5)
```

The programmer could now reason about the battery as an entity without worrying about how its internal state was represented or updated.

With languages such as C++ and Java, this way of thinking became widely adopted.

Humans could increasingly think in terms of systems and interactions.

### From Describing Procedures to Describing Results

Another important development was declarative programming.

Consider SQL. You specify what data you want, and the database decides how to retrieve it, whether to use an index, and how to optimize the query.

Mathematical optimization follows a similar philosophy. You specify an objective function and constraints, and the solver figures out how to find a solution.

Of course, the algorithms behind these solvers remain important. Many researchers devote their careers to improving them. But most users no longer need to think about how they work.

Notice what has happened here.

Humans are increasingly able to describe **what they want**, leaving the machine to figure out **how to get it**.

### From Implementing Algorithms to Composing Capabilities

Then came the tools that most of us are familiar with: MATLAB, Python, NumPy, PyTorch, and countless other libraries and frameworks.

Years of algorithmic research and engineering became accessible through a few lines of code.

Our work increasingly became selecting tools, composing capabilities, and designing workflows.

Machine learning took this abstraction even further. Consider prediction or classification. We used to manually design rules, features, and relationships. Increasingly, these relationships could be learned from data.

Anyone who has witnessed the evolution of computer vision knows what I mean.

## And Now, Agents

Looking back at this history, doesn't the arrival of AI agents feel surprisingly natural?

Except this time, we are living through the history ourselves. How cool is that?

Agents are taking abstraction one step further. Algorithm selection, tool selection, code generation, and increasingly entire problem-solving workflows can be delegated to machines.

Writing code is becoming cheap. Running experiments is becoming cheap. Trying out ideas is becoming cheap.

So what is left for humans to do?

**What do you want? And what do you think the thing you want should look like?**

I believe this is where research taste comes in.

Consider the preamble to the U.S. Constitution, written in 1787. It sets out a vision of a more perfect union, justice, domestic tranquility, common defense, general welfare, and liberty.

Imagine the government as a gigantic multi-agent system.

The preamble reads remarkably like a high-level system prompt. It articulates what the system should strive for while leaving generations of people and institutions to work out much of the implementation.

The Founding Fathers were vibe coding at a rather impressive level of abstraction.

Now, increasingly, anyone with access to an AI agent can operate at a higher level of abstraction too.

What problem do you care about? What do you believe a good solution should look like? Why?

You can then rapidly experiment, iterate, and refine your thinking.

## So, What Is Research Taste?

Consider Yann LeCun.

He has a big problem that he cares about: building intelligent machines. He also has a vision of what intelligence should look like. Learning useful representations of the world is central to that vision. He has ideas about what makes a good representation, and JEPA is one of his major attempts to realize those ideas.

Rich Sutton has his own understanding of intelligence. He has *The Bitter Lesson*, a vision centered around learning and search, and, together with David Silver, *Welcome to the Era of Experience*. Reinforcement learning is central to his research philosophy.

These researchers have developed their own views of what matters, what intelligence should look like, and what might get us there.

**What is your understanding?**

What is mine?

At the moment, my intuition is that representation and search are central to intelligence. But I still need to read, think, and experiment much more to develop this intuition.

I believe an intelligent system should have high-quality representations and the ability to continually learn. I suspect that short-term and long-term memory should play an important role in structuring this learning, and that continual learning should happen through interaction with the world.

These are my current beliefs. They naturally guide me toward reinforcement learning, representation learning, and continual learning.

I am personally less interested in AGI as an ultimate goal. I don't particularly want to serve a robot overlord. Admittedly, I haven't thought through that position very carefully either.

The point is that having a vision gives you a basis for deciding what matters. It guides what you read, what you investigate, and what you consider meaningful progress.

## From Research Taste to a Benchmark

In the agent era, research is increasingly moving toward a remarkably simple formulation:

**You decide what you want, turn it into a benchmark, and let the agent hill-climb.**

The more clearly you understand what you want, the better you can guide the agent.

Of course, you probably won't know exactly what you want at the beginning. Through experimentation, you refine your understanding, develop clearer hypotheses, and gradually arrive at better task definitions, constraints, and success criteria.

Some of the central challenges in agent research today are the mismatch between human intentions and the objectives understood by agents, as well as the accumulation of errors over long execution horizons.

But on the human side, research taste is becoming an increasingly important requirement.

You can ask an agent to optimize something. You still need to decide what is worth optimizing.

## How Do You Develop Research Taste?

My suggestion is to start by making a bold wish.

Pick something ambitious. Something that genuinely matters to you. Something you probably cannot achieve anytime soon.

I want to understand intelligence.

I want to cure aging.

Hell, I want to make a hundred million dollars!

Then start asking questions.

Why do I want this? What would achieving it actually look like? How might I get there? Why do I believe this particular approach could work?

Every answer contains assumptions. Keep questioning those assumptions.

You will probably reach a point where you realize that you have no idea how to answer your own questions.

That can be uncomfortable. But I think this is precisely where the interesting part begins.

Keep asking. Read with those questions in mind. Observe the world. Run experiments. Test your assumptions. Change your mind when the evidence tells you to.

Gradually, your vision will become clearer. You will develop a stronger sense of what matters and what does not. You will have better questions, better hypotheses, and better ways of judging progress.

This is how I think research taste is developed.

For the past eighty years, we have been building tools that allow humans to think at increasingly higher levels of abstraction. AI agents are continuing that trajectory.

And now, after decades of figuring out how to tell machines what to do, we are increasingly confronted with a much more personal question:

**What do you actually want?**

Dream boldly. Ask why. Carry your questions with you.

The possibilities are endless.

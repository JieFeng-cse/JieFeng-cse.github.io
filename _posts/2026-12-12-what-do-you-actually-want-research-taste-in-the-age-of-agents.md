---
layout: blog_post
title: "What Do You Actually Want? Research Taste in the Age of Agents"
title_zh: "Agent 时代，你到底想要什么？——谈科研品味及其塑造"
date: 2026-12-12
permalink: /blog/what-do-you-actually-want-research-taste-in-the-age-of-agents/
bilingual: true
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

<div class="lang-split" hidden></div>

这次写的真的比较长比较绕，所以提前给出 **TL;DR：**

我认为，科研品味在于找到一个宏大的问题（一时半会儿解决不了），认为这个问题重要，并对这个问题理想的解有一个看法。这个看法会告诉你什么东西重要，什么东西不重要。

怎么去塑造这个科研品味呢，我自己的方法是：不停地去问为什么？为什么这个问题重要，为什么这个解可能是好的？去解构背后的假设。

这个问题会让你惶恐，因为你很可能不知道如何回答。这需要一点勇气，但是，请问下去。然后不断尝试，去验证。在这个过程中，你会塑造你的科研品味。我也正在这个进程中，共勉。

**暴论：**

**三个代表，就是江主席对国家机器这个 Agent 系统，提出的 Vibe Coding Prompt。**

下文你会看到什么，我的梳理过程。我从编程语言的历史为锚点，梳理了我的思考过程，希望能有所启发。

## 一、为什么科研品味重要？

Agent 的极速发展，带来了极速的焦虑蔓延，执行层的价值一步步减少，几乎所有的先行者给出的答案都是，提升科研品味。

所以问题就到了，什么是所谓的科研品味，以及如何提升科研品味。

我已经写过一次科研品味，我之前的想法是，你关注的是什么问题，你认为什么有价值，就是你的科研品味。但是我一直都觉得，这个写得不够具体，当时也没有想到该如何进一步深化。

今天突然福至心灵，于是记录一下。

首先，为什么科研品味重要，它在做什么？

## 二、编程语言的抽象化历史

我想要稍微（很长）梳理一下历史，来给它一个坚实的注脚。编程语言从1940年代发展至今，是一部人类不断将实现细节交给机器，提高思考层次的历史。

### 机器语言与汇编语言

1940年代的机器语言，就是0101010，人需要了解 CPU 指令、寄存器、内存地址的二进制表示，来编程。

这太难了，硅基思维碳基生物如何理解。

怎么办，要用人类能理解的符号替代二进制指令。这带来了汇编语言，这样至少做到对程序的理解。这一步二进制变成了符号，但是符号仍然需要按机器指令的逻辑来编程。

### 高级语言

机器指令的逻辑太诡异了，这不符合开发人员的思考逻辑。于是进一步发展，高级语言，代表有1957年的 FORTRAN，科学家可以直接使用接近数学公式的语言描述计算。

直观一点，用 x86 汇编语法举例，`c = a + b` 是这样的：

```asm
MOV EAX, [a]    ; 从内存读取 a，存入寄存器 EAX
ADD EAX, [b]    ; 将 b 加到 EAX
MOV [c], EAX    ; 将计算结果写入内存 c
```

高级语言时代，你终于可以

```
c = a + b
```

了！这是飞跃！

这下终于，不需要专门的机器语言程序员也可以写代码了，可怜1940–1950年代的程序员，失业了（如果没有在学习迭代的话）。

### 结构化编程

结构化编程时代，1960–1970年代，Pascal、C 出现，1968年，Dijkstra 发表了著名的 *Go To Statement Considered Harmful*，这个我们现在觉得不可理解的 paper，在当时有重要的影响。

结构化编程开始强调循环、条件分支、函数、层次化结构。函数成为了人们需要理解的计算单元。抽象掉了底层控制流和内部实现（那些 GOTO），人负责算法分解和逻辑设计。

但是大型的软件中，大量函数和数据之间的依赖关系难以管理。

这是什么意思呢？

函数封装了计算过程，但不一定封装计算所依赖的数据和状态。

```python
soc = 0.5
capacity = 100
efficiency = 0.95

def charge(power):
    global soc
    soc += power * efficiency / capacity

def discharge(power):
    global soc
    soc -= power / efficiency / capacity

def calculate_profit(price):
    return soc * capacity * price
```

### 面向对象编程

下一步就是解决这个问题，基本思考单位从计算过程（函数），转变为具有状态和行为的实体（对象）。这就来了面向对象编程。

```python
class Battery:
    def __init__(self):
        self.soc = 0.5
        self.capacity = 100
        self.efficiency = 0.95

    def charge(self, power):
        self.soc += power * self.efficiency / self.capacity

    def discharge(self, power):
        self.soc -= power / self.efficiency / self.capacity
```

代表就是 C++、Java。现在，程序员不需要知道内部状态如何存储了。

### 声明式编程

然后是声明式语言，比如说 SQL，以及各种数学优化建模语言。此前，编程需要人们描述计算过程，声明式编程开始直接允许人们描述结果。

SQL 里，人只需要定义想得到什么数据，数据库自行决定如何搜索，是否使用索引。

数学优化也是一样，人只定义目标函数和约束条件，求解器负责寻找解。当然我不是说背后的求解就不重要了，依然有很多人在做，只是绝大部分使用者就不再考虑背后的内容。

### 1990年以后

我们更为熟悉，Python、MATLAB、NumPy、PyTorch 进一步提高抽象程度。大量的成熟算法和工程实现变成了调用，人负责选择工具，组合能力，设计工作流。

机器学习的到来其实改变了很多东西。比如预测，以前需要手动定义关系，现在这些关系是学习的。比如分类，学 CV 的同学都知道这个过程。

## 三、Agent 时代

梳理了这个历史以后，是不是 Agent 时代的来临其实挺自然的。

**只是这次我们不再看历史，我们就在历史的进程中。（震撼！）**

这一次进一步抽象了算法选择，甚至工具选择（要哪个包），代码编写都已经变得廉价，越来越多的求解过程以及工程实现都可以抽象掉了。

那么现在人的工作在哪里呢？

**你想要什么？你想要的这个东西，你觉得是什么样子的？**

我觉得科研品味就是在解决这个问题，所以它很重要。

三个代表提出，中国共产党要代表中国先进生产力的发展要求，代表中国先进文化的前进方向，代表中国最广大人民的根本利益。

这就是江主席在最高层 Vibe Coding，他提出了要求，然后 Agent 开始执行。

现在，每个拥有 Agent 的人都可以这么做。你关注的问题是什么，你觉得应该有的解是什么，为什么？然后你快速迭代，完善你的思考。

在这个框架下，Yann LeCun 认为智能是很重要的问题，representation 是核心，并对高质量的 representation 有一系列定义，核心尝试方法论是 JEPA。

Sutton 有一套理解，有 *The Bitter Lesson*，有 *Era of Experience*，有他认为的 RL paradigm。

**你的理解是什么？**

我的理解是什么？我目前的理解偏向于 representation 和 search 是核心，但是我需要更多的阅读去进一步地梳理。

我认为良好的智能应该是有高质量的 representation，应该有不断学习的能力，学习应该由长短期记忆来 structure，不断学习由交互实现。

这是我核心的观点，于是我会去关注 RL、representation learning、continual learning。

我个人不那么追求 AGI，因为我不想伺候 robot lord（其实没仔细想为什么）。

我最关注的问题是，能源问题，我认为这是人类核心问题，我目前最关注的是能源调配问题。因为能源向来是分配不均的，高效使用能源是人类长期发展的重要因素。

## 四、什么是科研品味？

所以回到主题，在 Agent 时代，这个问题终于抽象成了，你想要什么？

**你想要的东西变成 benchmark，然后 Agent 开始 hill-climb。**

你想要的越清晰，Agent 做得越好。

于是，research taste 变成了对使用者的要求，你想要什么，你的想法是什么，然后通过不断的尝试，让想法清晰，让路线明确，有越来越好的任务定义、约束和成功标准。

这个时代，Agent 的问题在于人的目标和 Agent 理解的目标的错配，错误的积累，这是目前 Agent 研究的重要问题（是么，不准确的话欢迎批评指正）。

## 五、如何塑造科研品味？

我觉得想要让 research taste 变好，先大胆地，许下你的愿望。

**我要赚一个亿！**

然后，你要怎么赚？为什么这条路能走通？

这些追问在追究这些判断背后的假设，不断的追问会一步步塑造科研品味。当然这些追问需要你的观察、实验来佐证。

**大胆想，大胆问，带着问题前进，一切皆有可能。**

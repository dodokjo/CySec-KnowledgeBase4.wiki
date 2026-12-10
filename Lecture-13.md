<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lecture 13: So AI Will Save Us? (AI Agents, Guest Lecture)</h1>
<h2>Lecture Notes</h2>
<p>Guest lecture by <strong>Jacky Mallett</strong>, 9 December 2026. The lecture is a critical look at what "AI" actually is: where its knowledge comes from, who produces the training data, how coding agents work under the hood, and why tools like ARTEX are a security problem.</p>
<p>Main takeaways:</p>
<ul>
<li>"AI" is not one technique. It is an umbrella over many machine learning and non-ML methods.</li>
<li>A model is only as good as its training data. That data comes from scraped and pirated content, user conversations and a large industry of paid human "experts".</li>
<li>An agent is simply an LLM inside a loop that decides what to do next. The sophistication is in the harness around the loop, not in the loop itself.</li>
<li>Agentic tools are <strong>dual-use</strong>: the same pentest harness that helps a defender also enables machine-speed intrusions.</li>
<li>"AI or UI?" A natural-language interface makes computers easier to use, but that does not make it intelligent.</li>
</ul>
<p>The lecturer's own framing: AI as <strong>"crystallised intelligence of a particular moment"</strong>. A model reflects what its training data knew when it was trained, which raises the question of who keeps it up to date.</p>
<h2>AI Whistlestop Tour</h2>
<p>Techniques that have evolved rapidly over the last 10 years:</p>
<ul>
<li>Reinforcement Learning</li>
<li>Evolutionary Programming / Genetic Algorithms</li>
<li>Feedback Learning</li>
<li>Deep Learning</li>
<li>Human in the Loop (HITL)</li>
<li>Retrieval-Augmented Generation (RAG)</li>
</ul>
<p>At the same time, the amount of data being collected has exploded: computer logs, photos and film, TV/film subtitles, and sensor data (temperature, climate, medicine).</p>
<h3>AI is an umbrella term</h3>
<p>The lecture showed (ChatGPT-generated) slides to make the point that "AI" covers many subfields:</p>

Layer | Contains
-- | --
Artificial Intelligence (AI) | The broad umbrella: learning, reasoning, planning, perception and action
Machine Learning (ML) | Learning from data and experience: decision trees, SVMs, Bayesian methods, clustering
Deep Learning (DL) | Multilayer neural networks: Transformers & LLMs, CNNs & vision, diffusion & generative models, GNNs & deep RL
Outside ML | Symbolic reasoning, knowledge representation, search & planning, rule-based systems


<p>The lecture also showed one of ARTEX's skill files (<code>api-recon/SKILL.md</code>), which defines the scope, allowed and prohibited actions, and "boundaries the agent must read". It is essentially rules of engagement written for an AI (compare with [[Lecture 11]]).</p>
<blockquote>
<p>⚠️ <strong>"Did we have the safe internet use talk yet?"</strong> There are about 1500 GitHub hits for ARTEX clones, many of which have probably been <strong>backdoored</strong>. Do not run it on any computer you care about, or on your home network. Talk to the lecturer if you want facilities to experiment with it.</p>
</blockquote>
<h3>Harnesses and the "Bitter Lesson"</h3>
<p>The lecture ended the section with a Dec 2026 paper, <strong>FREEHAND: The Bitter Lesson Comes to Agent Harnesses</strong> (Microsoft Research and collaborators). The Bitter Lesson says that knowledge we build into AI systems helps at first but is eventually outgrown by general methods. The paper argues this now applies to harnesses: instead of hard-coding prompts, tools and timeouts, give the model a shell, its own memory and a meter, and let it decide the rest. Their conclusion: <em>as models grow stronger, the best harness is the one that decides the least.</em></p>
<p>Security angle (our note): a harness that "decides the least" also restricts the least. Compare with least privilege and HITL in [[Lecture 09]].</p>
<h2>AI or UI?</h2>
<ul>
<li><em>A lookup table isn't intelligent.</em></li>
<li><em>Neither is a natural language user interface.</em></li>
<li><em>...but it does make using computers easier.</em></li>
</ul>
<p>Slides used to make the point:</p>
<ul>
<li>A still from <em>The Wizard of Oz</em> (the "man behind the curtain"): what looks like intelligence may just be an interface.</li>
<li>A forecast of connected IoT devices growing to over 50 billion by the mid-2030s (IoT Analytics, Oct 2025): more and more devices that will be controlled this way.</li>
<li>A process flow for <strong>mortgage authorisation at a small bank</strong>: a huge, tangled diagram that shows how complex the real processes are that an "AI" interface would sit on top of.</li>
</ul>
<h2>Terminology</h2>
 [View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-13---ai-agents)

| Term | Definition | Context / Example | Related Concepts | Source |
| --- | --- | --- | --- | --- |
| Reinforcement Learning (RL) | A machine learning method in which a system learns through rewards and penalties. | An AI system improves its decisions based on feedback from its actions. | Machine Learning, Feedback Learning | Lecture 13 slides |
| Genetic Algorithm | An optimization method inspired by natural selection that improves candidate solutions over successive generations. | Selecting and improving possible solutions to a complex problem. | Evolutionary Programming, Optimization | Lecture 13 slides |
| Deep Learning | A machine learning approach that uses neural networks with multiple layers. | Training a model to recognize patterns in large amounts of data. | Neural Networks, Machine Learning | Lecture 13 slides |
| Retrieval-Augmented Generation (RAG) | A technique that provides an AI model with retrieved external information when generating responses. | An AI assistant retrieves information from internal company documents. | LLM, Information Retrieval, Context Window | Lecture 13 slides |
| Training Data | Information used to teach a machine learning model. | Models may learn from books, source code, transcripts and public databases. | Dataset, Model Training, Data Quality | Lecture 13 slides; [Hugging Face Datasets](https://huggingface.co/datasets) |
| Data Annotation | The process of adding labels or descriptions to data for machine learning. | Human experts classify examples used during model training. | Training Data, Supervised Learning | Lecture 13 slides |
| A/B Testing | Comparing two versions of a system or response to evaluate their performance. | Human evaluators compare two AI-generated answers. | Human in the Loop, Model Evaluation | Lecture 13 slides |
| Coding Agent | An AI agent designed to perform software development tasks. | An agent proposes code changes and checks whether software tests pass. | AI Agent, Software Development, Code Review | Lecture 13 slides |
| Agent Autonomy | The degree to which an AI agent can make decisions and perform tasks independently. | A chatbot responds to questions, while a more autonomous agent can complete defined tasks. | AI Agent, Human Oversight | Lecture 13 slides |
| Tool Calling | The mechanism through which an AI model requests the use of an external tool or function. | An assistant requests information from a document search tool. | AI Agent, API, Harness | Lecture 13 slides |
| Agent Loop | A repeated process in which an agent evaluates information and performs actions until a stopping condition is reached. | An agent repeatedly checks whether an assigned task has been completed. | Control Flow, Tool Calling, Resource Consumption | Lecture 13 slides |
| Agent Memory | Information retained or retrieved by an agent to support its decisions and tasks. | An assistant remembers the status of an unfinished task. | Context Window, RAG, Shared State | Lecture 13 slides |
| Heartbeat | A periodic mechanism that allows an agent to check whether attention or action is required. | An assistant periodically checks for pending tasks. | Scheduling, Agent Autonomy, Monitoring | Lecture 13 slides |
| Token Consumption | The number of tokens processed or generated during AI operations. | Monitoring token usage helps estimate costs and identify excessive processing. | Resource Consumption, Agent Loop, Cost Monitoring | Lecture 13 slides |
| Cybersecurity Benchmark | A standardized evaluation used to measure cybersecurity capabilities. | Evaluating AI systems using controlled cybersecurity assessment tasks. | Model Evaluation, AI Security | Lecture 13 slides |
| Dual-Use Technology | Technology that can be used for both legitimate and harmful purposes. | ARTEX is discussed as an example of security testing technology that was also misused. | Ethical Hacking, AI Security, Authorization | Lecture 13 slides; Further Studies |
| Software Supply Chain Risk | The risk introduced by relying on potentially compromised external software or dependencies. | An unofficial software fork may contain a malicious backdoor. | Backdoor, Trust Boundary, Software Integrity | Lecture 13 slides; Further Studies |

<h3>Agent:</h3>
<ul>
<li>A system where an LLM dynamically decides the control flow of an application.</li>
</ul>
<h3>Harness:</h3>
<ul>
<li>The code around the model's loop that manages context, tools, memory and limits.</li>
</ul>
<h3>Heartbeat:</h3>
<ul>
<li>A scheduled check-in that lets an autonomous agent act without being prompted.</li>
</ul>
<h3>Token:</h3>
<ul>
<li>The unit text is split into before a model processes it; roughly ¾ of an English word. Also the unit for billing and load.</li>
</ul>
<h3>SFT (Supervised Fine-Tuning):</h3>
<ul>
<li>Training a model further on example conversations with the desired answers.</li>
</ul>
<h3>MCP (Model Context Protocol):</h3>
<ul>
<li>An open standard for connecting AI applications to external tools and data.</li>
</ul>
<h3>Dual-use technology:</h3>
<ul>
<li>Technology that can be used both to defend and to attack, e.g. ARTEX.</li>
</ul>
<h2>Tools &amp; Commands</h2>
<h3>Hugging Face datasets:</h3>
<p><code>https://huggingface.co/datasets</code></p>
<ul>
<li>Purpose: browse the actual training data used for models (the dataset viewer shows individual rows)</li>
</ul>
<h3>YARA:</h3>
<pre><code>rule DebuggerCheck__PEB : AntiDebug DebuggerCheck
{
    meta:
        weight = 1
        Author = "naxonez"
    strings:
        $ = "IsDebugged"
    condition:
        any of them
}
</code></pre>
<ul>
<li>Context: the YARA rule shown as AI training data in the lecture</li>
<li>Purpose: flags files containing the string <code>IsDebugged</code>, a sign of anti-debugging checks used by malware</li>
</ul>
<h2>Additional research</h2>
<ul>
<li><strong>What if the expert's answer is wrong, or not quite right?</strong> Who checks the people who check the AI? (Lecture 13)</li>
<li><strong>How many people created the existing web content</strong>, and how do we keep models up to date once they are trained? (Lecture 13)</li>
<li><strong>Did we have the safe internet use talk yet?</strong> Why are clones of a removed security tool likely to be backdoored? Compare with <em>Software Supply Chain Risk</em> and <em>Hallucination Squatting</em> in the glossary.</li>
<li>Is an agent that "decides the least" (FREEHAND) compatible with least privilege and HITL from [[Lecture 09]]?</li>
</ul>
<h2>Online Resources</h2>
<ul>
<li><a href="https://huggingface.co/datasets">Hugging Face Datasets</a>: where the training data shown in the lecture is hosted</li>
<li><a href="https://github.com/sunblaze-ucb/cybergym">CyberGym (GitHub)</a> and <a href="https://arxiv.org/abs/2506.02548">paper on arXiv</a>: benchmark of AI agents on 1,507 real vulnerabilities across 188 projects</li>
<li><a href="https://modelcontextprotocol.io/">Model Context Protocol</a>: the standard ARTEX's worker agents use for plugins</li>
<li><a href="https://virustotal.github.io/yara/">YARA documentation</a>: pattern matching for malware researchers</li>
<li><a href="https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens">OpenAI: Understanding and counting tokens</a>: source of the token estimates (cited in the slides)</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Lecture 13: So AI Will Save Us? (AI Agents, Guest Lecture)

## Lecture Notes

Guest lecture by **Jacky Mallett**, 9 December 2026. The lecture is a critical look at what "AI" actually is: where its knowledge comes from, who produces the training data, how coding agents work under the hood, and why tools like ARTEX are a security problem.

Main takeaways:

- "AI" is not one technique. It is an umbrella over many machine learning and non-ML methods.
- A model is only as good as its training data. That data comes from scraped and pirated content, user conversations and a large industry of paid human "experts".
- An agent is simply an LLM inside a loop that decides what to do next. The sophistication is in the harness around the loop, not in the loop itself.
- Agentic tools are **dual-use**: the same pentest harness that helps a defender also enables machine-speed intrusions.
- "AI or UI?" A natural-language interface makes computers easier to use, but that does not make it intelligent.

The lecturer's own framing: AI as **"crystallised intelligence of a particular moment"**. A model reflects what its training data knew when it was trained, which raises the question of who keeps it up to date.

## AI Whistlestop Tour

Techniques that have evolved rapidly over the last 10 years:

- Reinforcement Learning
- Evolutionary Programming / Genetic Algorithms
- Feedback Learning
- Deep Learning
- Human in the Loop (HITL)
- Retrieval-Augmented Generation (RAG)

At the same time, the amount of data being collected has exploded: computer logs, photos and film, TV/film subtitles, and sensor data (temperature, climate, medicine).

### AI is an umbrella term

The lecture showed (ChatGPT-generated) slides to make the point that "AI" covers many subfields:

| Layer | Contains |
|---|---|
| Artificial Intelligence (AI) | The broad umbrella: learning, reasoning, planning, perception and action |
| Machine Learning (ML) | Learning from data and experience: decision trees, SVMs, Bayesian methods, clustering |
| Deep Learning (DL) | Multilayer neural networks: Transformers & LLMs, CNNs & vision, diffusion & generative models, GNNs & deep RL |
| Outside ML | Symbolic reasoning, knowledge representation, search & planning, rule-based systems |

Other example subfields shown: search and optimization (genetic algorithms, simulated annealing, Monte Carlo tree search, Bayesian optimization...) and robotics/embodied AI (SLAM, autonomous vehicles, vision-language-action models...).

## Where Does AI's Knowledge Come From?

### Training inputs

- Recorded and transcribed material, e.g. **all Icelandic parliament sessions**, which are used for local efforts to train Icelandic models
- TV and film subtitles
- A large corpus of **pirated books and papers** (Sci-Hub, torrents), plus purchased and scanned second-hand books
- Public databases (court cases, etc.)
- GitHub (owned by Microsoft)

### What companies are also mining

- Your questions and conversations with the AI
- Supervised self-retraining
- A/B testing of responses, with humans in the loop
- Internal data sources added through RAG
- Ansible collections of bash/PowerShell system scripts
- Exam and problem-set databases (e.g. Chegg)
- Standards, CVEs and "oodles of PowerPoint presentations"
- Input from paid "experts"

### The expert-training industry

There are 20+ companies (e.g. Appen, Micro1, Merco, SuperAnnotate, Rise Data Labs, TransPerfect, Gloz) hiring people to annotate data, rate model answers and write better ones. The lecture showed a real listing for an **"Icelandic Specialist"** (up to $40/hour, remote) whose job is to rate AI output in Icelandic and write correct answers when the model fails.

Iceland context: the government had an earlier agreement with OpenAI, at least two local companies are building their own models, and Anthropic and Iceland's Ministry of Education and Children announced a national AI education pilot for teachers.

**Back-of-the-envelope calculation from the lecture:**

Expert rates range from about $10/h (police experience) to $250+/h (specialised medical), so assume an average of $100/h. If $1 billion were paid out to experts, how many people is that?

$$\text{full-time employees} = \frac{\text{total paid}}{\text{hourly rate} \times \text{hours per year}} = \frac{\$1{,}000{,}000{,}000}{\$100/\text{h} \times 2000\ \text{h}} = \frac{1{,}000{,}000{,}000}{200{,}000} = 5000$$

So **about 5000 full-time employees**, or **10,000 to 15,000 part-time**. (The 2000 hours per year, i.e. 40 h × 50 weeks, is our assumption to make the lecture's figure work.)

Questions the lecturer posed:

- What if the expert's answer is wrong, or not quite right?
- How many people created the existing web content that this is meant to replace?
- How do we keep all of this up to date?

## Training Data

Training datasets are openly available on **Hugging Face** (huggingface.co/datasets). Examples shown in the lecture:

- **nvidia/Nemotron-SFT-Agentic-Finance-v1**: user/assistant conversations answering finance questions from SEC filings, with scoring metadata (reward, pass@k). About 788,000 rows of this.
- A **YARA rule** training example: a prompt asking for a YARA rule that detects the `IsDebugged` string in a PE file, together with the model's answer.
- **Cybersecurity-Dataset-Fenrir-v2.0**: a system prompt that tells the model it is a cybersecurity expert, followed by Q&A about attack chains and incident-response playbooks.
- **openbmb/UltraData-SFT-Agent**: coding-agent conversations, including the tool definitions (e.g. a `shell` function) that the agent can call.

Security takeaway: whatever is in these datasets (including mistakes, bias or poisoned examples) is what the model learns. See *Data Poisoning* in [[Lecture 09]].

## Eternal November: Coding Agents

### What is an agent?

From the handbook quoted in the lecture: *an agent is a system where an LLM dynamically decides the control flow of an application.* Everything else (tools, memory, planning, multi-agent) is an enhancement on top of that core idea.

The simplest possible agent:

```python
while True:
    response = llm(messages)
    if response.has_tool_calls:
        results = execute(response.tool_calls)
        messages.append(results)
    else:
        return response.text
```

This loop powers everything from small coding agents to large ones. *The sophistication is in what wraps this loop, not the loop itself.*

The lecture contrasted this with a classic **real-time program**, which also runs in an infinite loop but checks for events on a fixed schedule (`while(true)` checking the time every 30 seconds, then servicing an event list). The difference is that the agent's control flow is decided by the LLM, not by the programmer.

### Taxonomy of agents (by autonomy)

| Level | Description | Examples |
|---|---|---|
| L1: Chatbot | Responds to questions, no tools | Basic ChatGPT |
| L2: Tool-User | Can call tools when asked | Claude with search |
| L3: Task Solver | Autonomously solves defined tasks | SWE-agent, Aider |
| L4: Autonomous | Sets own goals, works proactively | OpenClaw heartbeat, Hermes |
| L5: Self-Improving | Improves own capabilities over time | Hermes self-evolution |

### Heartbeat

An L4 agent does not wait for the user. A **heartbeat** is a scheduled job (pseudo-code shown for OpenClaw, run by cron every 30 minutes) that:

1. Assembles context from files such as `AGENTS.md`, `SOUL.md`, `tasks.md` and memory ("pending tasks")
2. Asks the LLM: *"Check your task list. If anything needs attention, handle it and report. Otherwise reply HEARTBEAT_OK."*
3. If the reply is `HEARTBEAT_OK`, the user sees nothing; otherwise the user is notified.

Security angle (our note): the agent acts on its own schedule using whatever is in its context files and memory, so anyone who can write to those files can steer it.

### An example coding agent

Issue + codebase → **Language Model** ⇄ tool calls/responses ⇄ **environment simulator (Linux system)** → model patch + PR description → **unit tests** (pass or fail).

### Tokens

When you send text to a model, the text is split into tokens, the model processes them, and it generates output tokens. For reasoning models, these include internal reasoning tokens that aren't shown.

Rough estimates for English (from OpenAI's help page, shown in the lecture):

- 1 token ≈ 4 characters
- 1 token ≈ ¾ of a word
- 100 tokens ≈ 75 words

Tokens are a **very crude way of measuring input load**, but they are what's used.

- **Customer side:** a way to charge for usage.
- **AI company side:** link input to output load and cost, detect looping, and monitor and improve costs (GPU load etc.). The internal "thinking" prompts also count.
- **Implication:** users have different loads, so companies can target high-load users and encourage or discourage them (e.g. token usage resets).

### AI agents as attack and defense tools

**CyberGym** is a benchmark for evaluating AI agents' real-world cybersecurity capabilities at scale (github.com/sunblaze-ucb/cybergym). Its own README warns: *deploy everything locally, do not expose any part of it to the public internet.*

The lecture also showed an AI-generated forensics script ("Analyze shell history and command execution") that loops over every user's `.bash_history` and flags suspicious commands (`wget`, `curl`, `nc`, `base64`, `chmod 777`, `nmap`, `hydra`, `history -c`, `crontab`, `/dev/tcp`...). It links back to [[Lecture 03]] (history file leaks) and [[Lecture 04]] (logging and auditing).

### ARTEX

| | |
|---|---|
| What | Open-source, self-hosted **AI agent harness** (Go, Next.js console, PostgreSQL) that automates end-to-end penetration testing from natural-language objectives |
| Model-agnostic | Connects to external APIs (Claude, GPT, DeepSeek, local models) |
| Planner agent | Breaks plain-language goals into actual attacks |
| Worker agents | Use standard tools (nmap, scanners) and custom MCP plugins |
| Shared state | Logs discoveries in an asset graph and an exploration graph |
| Focus | Web app & API flaws: SQLi, XXE, SSRF, IDOR, auth bypass, credential stuffing |
| Dual-use | Released July 2026 for authorized testing; original repo removed October 2026 after widespread abuse |
| Impact | Active forks remain widespread; enables machine-speed intrusions and sub-3-hour privilege escalation |

The lecture also showed one of ARTEX's skill files (`api-recon/SKILL.md`), which defines the scope, allowed and prohibited actions, and "boundaries the agent must read". It is essentially rules of engagement written for an AI (compare with [[Lecture 11]]).

> ⚠️ **"Did we have the safe internet use talk yet?"** There are about 1500 GitHub hits for ARTEX clones, many of which have probably been **backdoored**. Do not run it on any computer you care about, or on your home network. Talk to the lecturer if you want facilities to experiment with it.

### Harnesses and the "Bitter Lesson"

The lecture ended the section with a Dec 2026 paper, **FREEHAND: The Bitter Lesson Comes to Agent Harnesses** (Microsoft Research and collaborators). The Bitter Lesson says that knowledge we build into AI systems helps at first but is eventually outgrown by general methods. The paper argues this now applies to harnesses: instead of hard-coding prompts, tools and timeouts, give the model a shell, its own memory and a meter, and let it decide the rest. Their conclusion: *as models grow stronger, the best harness is the one that decides the least.*

Security angle (our note): a harness that "decides the least" also restricts the least. Compare with least privilege and HITL in [[Lecture 09]].

## AI or UI?

- *A lookup table isn't intelligent.*
- *Neither is a natural language user interface.*
- *...but it does make using computers easier.*

Slides used to make the point:

- A still from *The Wizard of Oz* (the "man behind the curtain"): what looks like intelligence may just be an interface.
- A forecast of connected IoT devices growing to over 50 billion by the mid-2030s (IoT Analytics, Oct 2025): more and more devices that will be controlled this way.
- A process flow for **mortgage authorisation at a small bank**: a huge, tangled diagram that shows how complex the real processes are that an "AI" interface would sit on top of.

## Definitions

Full definitions are on the [[Terminology Glossary]] page (Lecture 13 section). Short versions:

### Agent:
- A system where an LLM dynamically decides the control flow of an application.

### Harness:
- The code around the model's loop that manages context, tools, memory and limits.

### Heartbeat:
- A scheduled check-in that lets an autonomous agent act without being prompted.

### Token:
- The unit text is split into before a model processes it; roughly ¾ of an English word. Also the unit for billing and load.

### SFT (Supervised Fine-Tuning):
- Training a model further on example conversations with the desired answers.

### MCP (Model Context Protocol):
- An open standard for connecting AI applications to external tools and data.

### Dual-use technology:
- Technology that can be used both to defend and to attack, e.g. ARTEX.

## Tools & Commands

### Hugging Face datasets:
`https://huggingface.co/datasets`
- Purpose: browse the actual training data used for models (the dataset viewer shows individual rows)

### YARA:
```
rule DebuggerCheck__PEB : AntiDebug DebuggerCheck
{
    meta:
        weight = 1
        Author = "naxonez"
    strings:
        $ = "IsDebugged"
    condition:
        any of them
}
```
- Context: the YARA rule shown as AI training data in the lecture
- Purpose: flags files containing the string `IsDebugged`, a sign of anti-debugging checks used by malware

## Additional research

- **What if the expert's answer is wrong, or not quite right?** Who checks the people who check the AI? (Lecture 13)
- **How many people created the existing web content**, and how do we keep models up to date once they are trained? (Lecture 13)
- **Did we have the safe internet use talk yet?** Why are clones of a removed security tool likely to be backdoored? Compare with *Software Supply Chain Risk* and *Hallucination Squatting* in the glossary.
- Is an agent that "decides the least" (FREEHAND) compatible with least privilege and HITL from [[Lecture 09]]?


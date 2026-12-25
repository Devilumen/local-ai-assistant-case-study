# One Second to Answer

### Live Voice Calls with a Local 125B Model on a Single 16 GB GPU

*How we taught a local AI assistant to talk over Telegram, remember who it is talking to, use its tools and stop when
interrupted. Median latency in a real conversation, network excluded: 0.8 seconds.*

## The Result

| | First measurements | Now |
| --- | --- | --- |
| Test call, time to the first sound of the answer (median) | **4.6 s** | **1.1 s** |
| Real call, time to the first sound of the answer, network excluded | 1.8–3.2 s | median **0.8 s** |
| Longest conversation | 2 minutes | **11 minutes** |

Less than a day passed between the first measurement and the last.

### What it runs on

| | |
| --- | --- |
| GPU | NVIDIA RTX 5070 Ti, 16 GB |
| CPU | AMD Ryzen 7 9700X |
| RAM | 48 GB DDR5 |
| Language model | 125B MoE, 6B active: GPU and system RAM together |
| Speech recognition, language model, voice | all on this computer |
| Cloud AI services | none |
| Line | Telegram |

The call itself goes through Telegram, and web search goes to the internet.

### The latest real call

| | |
| --- | --- |
| Duration | 11 min 23 s |
| Answers | 27 |
| Median latency | **0.8 s** |
| Longest latency | 1.7 s |
| Answers within one second | **21 of 27 (78%)** |

![Latency of each of the 27 answers](calls_latency.svg)

### What exactly is measured

**Time to first audio**: from the person's last word to the beginning of the answer.

- **In a real call** the service itself keeps the time, and the network is not included. **In a test call** the time is
  taken from the sound at the far end of the line. The two numbers should not be compared with each other.
- **An "uh-huh" while the person is still talking does not count as an answer.** The number cannot be cheated by nodding
  along.
- **When a search is needed,** the first sound is a phrase like "let me check". The answer with the result comes later
  and is not part of these numbers. The search itself took 1.5 s in the latest call.

## What It Can Do

In a conversation, the assistant:

- listens, answers in its own voice and falls silent when interrupted;
- is rarely thrown off by a cough or an "uh-huh";
- remembers the person and carries out tasks without hanging up;
- speaks up by itself when the other side goes quiet for long;
- can call first, say goodbye and hang up.

## Not Just a Voice: the Same Assistant

A simple voice bot can answer quickly too. The task here was harder: the one on the phone had to be **the very same
assistant** as in the chat, with its memory and its duties.

**Memory.** Calls work with [DEVCORE MEMORIA](memoria.md), our memory system for people, and with the assistant's own
diary. It can:

- recall, in the middle of a conversation, what it was told before;
- write down something new, or correct what it remembers wrong, when asked to;
- remember the call itself later, in the chat.

**Tasks.** The main things people ask for in the chat can now be asked for out loud. The assistant:

- searches the web and reads pages;
- sets reminders that later arrive in the chat;
- knows what time it is and how long the call has been going.

Its rules allow it to say "done" only when the action has really been completed.

**Emotion in the voice.** "I'm fine" can be said in very different ways. The assistant can hear not only the words but
also **how** they are said: happy, sad, angry or calm. And it can take that into account in its answer.

It treats this as a guess, not a fact. When confidence is low, it assumes nothing, and it always trusts the words more
than the tone. This part is built and tested on voice recordings, but it was still switched off in the calls described
here.

In the latest call, talk and tasks came together in one conversation. The assistant was telling a story, paused on request to
search the web, talked about what it had found and **went back to the plot**. It also set a reminder, which later arrived
in the chat.

Every ability like this costs time: memory has to be read, a search has to finish, the result has to be thought over. So
the hard part was not to make it fast. It was to **make it fast without cutting anything off**.

## Why This Is Hard

In a chat, nobody notices a five-second pause. In a conversation, after two seconds you want to ask, "Hello?"

People don't notice it, but in an ordinary talk they do something almost impossible: they listen, understand, remember,
decide what to say and start speaking almost at once. Dozens of times in a row. The machine gets the same one second for
all of it.

### It is not one model, it is an orchestra

Several AI models stand behind every answer. One hears. Another works out whether the person has finished. A third
thinks. A fourth speaks. One more helps to search the memory. They were made by different people for different jobs, and
none of them knows the others exist.

Each is good on its own. But a conversation only happens when they play together and nobody comes in half a second late.
If one of them hesitates, the listener doesn't hear "model number three was late". They hear an awkward silence.

### And all of it at home

Conversations like this usually live in data centers, on racks of servers where a single GPU can cost more than our whole
computer. We have **one home PC**. In its free time it plays games, and the model has to be unloaded for that.

The language model takes about **44 GB**. The GPU has **16**. The model is almost three times bigger than the place it has
to fit into, and the voice has to live there too. So every gigabyte and every tenth of a second was a real fight: speed
one thing up, and another slows down.

When something is missing, you can't just rent a bigger server. You can only come up with something better.

### And nothing may be thrown away

The easiest way to speed up an assistant is to take a smaller model, switch off the memory and remove the tools. You get
a fast voice with nothing to say.

We kept everything: the large model, the memory of the person, the character, the search, the reminders, the right to
interrupt and the assistant's own right to hang up. And in a live conversation we got 0.8 seconds.

The number is not the most surprising part. The surprising part is that at some point you stop thinking about models,
gigabytes and seconds. You ask for a story, and you sit and listen. And then you remember that the voice on the phone
lives in the computer under your desk.

### What had to be solved

We don't disclose how it works inside, but these were the problems in front of us:

- the language model and the voice compete for one GPU;
- parts wait for each other where they don't have to;
- the first sound comes too late even when the answer is ready;
- the next phrase has to be ready while the previous one is still sounding;
- an answer has to stop instantly when the person interrupts, without forgetting how much of it they heard;
- the end of a thought has to be told from a pause, and an interruption from a cough.

## The Path, Stage by Stage

| Stage | What it was about | Test call latency |
| --- | --- | --- |
| 1. First conversation | everything worked together for the first time | **4.6 s** |
| 2. The voice | finding by ear where extra quality ends and extra waiting begins | **2.5 s** |
| 3. Teamwork | the parts stopped getting in each other's way | **1.8 s** |
| 4. The engine | what the model runs on was updated and retuned | **1.2 s** |
| 5. Real speech | interruptions, noise, long stories, silence | **1.1 s** |

### 1. First conversation

It happened, and that alone was a victory. But more than four seconds passed between the lines, and every one of them was
felt.

### 2. The voice

At first the voice was the main brake. We compared versions by ear, to make it faster without turning it into a robot.
Part of the synthesis had to be rewritten for conversation.

### 3. Teamwork

Then it turned out that each part was fast on its own, but together they waited for each other. This is where we rebuilt
the most, and where the strangest bugs were hiding.

### 4. The engine

We moved the model to a new version of the engine and kept the old one next to it in case we had to go back. Old and new
were compared within the same hour, otherwise the numbers lie.

### 5. Real speech

The last stage is hardly about seconds. People cough, nod along, interrupt, fall silent and ask to wait. The assistant has
to tell one from another.

## What We Heard Along the Way

No chart showed half of the problems. They were noticed by ear, in real and test conversations. The assistant:

- answered with one or two words;
- said the same thing twice;
- "swallowed" words and finished them later;
- started an interrogation when asked to be livelier: answers grew from 5 to 136 words.

All of this is fixed. The fixes were followed by new measurements and new live calls.

## How It Was Tested

- **Test calls** with a computer voice and made-up phrases.
- **More than a thousand random calls** per run: the test itself decides who speaks, falls silent or disappears, and when.
- **294 automated tests** for calls alone.
- **Blind listening** for voice quality.
- **A log without words:** only times and counters.

## Honest Caveats

- The first test measurement is based on 6 answers, the last one on 12. The sets of phrases differed between stages.
- Part of the voice speedup was paid for with the quality of the first phrase.
- Short pauses inside an answer still slip through now and then: two in the latest call, 0.09 and 0.3 s.
- Long phrases still sound worse than short ones.

## The Bottom Line

When we started, we hoped to fit into 2.5 seconds. Less than a day later, the median in a live conversation was 0.8.

And the assistant kept its memory, character, voice and tools. All of it runs on one home computer, with no cloud
services for speech recognition, speech synthesis or the language model.

Now the main question is a different one: how natural can such a conversation become?

## What's Next

The voice on long phrases, and group calls, where the assistant has to understand who is speaking.

*The inner workings of the calls stay closed for now. This is only the path and the results.*

**More from this project:** [Breaking the Latency Barrier](speed.md) · [125B on 16 GB](moe-on-16gb.md) ·
[Voice](voice.md) · [MEMORIA](memoria.md) · [COGNITIO](cognitio.md)

# MEMORIA

#### Beyond RAG

*DEVCORE MEMORIA — person-centric AI memory: an assistant that remembers people, not just conversations. A story
told in another chat is recognized 7/10 times instead of 0/10, with 0 invented outcomes in 24 answers.*

![DEVCORE MEMORIA — Person-Centric AI Memory. Remember the person.](../MEMORIA/memoria-cover.webp)

## What MEMORIA Is

**MEMORIA is the memory layer that lets the assistant remember people, not just conversations:** who someone is,
what they said about themselves, where and when they said it, and in which chat it may be known. It runs next to
the assistant's ordinary diary memory, not instead of it.

## Why an Assistant Needs to Remember People

The usual memory of an AI assistant is RAG: chunk past conversations, find similar pieces, hand them to the model.
That is how our assistant worked too. Each chat has its own diary of conversation summaries with semantic search
over it.

That is enough while the assistant talks to one person. With several people and several chats, three questions
come up that RAG does not answer:

1. **Who is this?** Someone from a group writes in private. Is it the same Alex, or a different one?
2. **How do I know this?** Did they say it themselves, did someone tell me about them, or did I conclude it?
3. **Where may I say it?** What someone shared in private must not be repeated in a group.

## The Example It Was Built For

> Alex, in a group chat: "On Friday I'm going on stage for the first time. I'm scared I'll forget the first line."
> Two days later he writes to the assistant in private: "I actually did it."
> The assistant: "So how did the first line go?"

To answer like this, the assistant has to:
- connect two different chats;
- recall the specific detail that worried him;
- not confuse him with another Alex;
- let him tell how it ended, instead of inventing the outcome.

## How It Works

### Three layers instead of text chunks

| Layer | What it stores |
| --- | --- |
| **Identity** | Telegram ID, current name, person or bot. Who is who is decided by code, not by the model. |
| **Evidence** | Chat, message, its edit version, author, the exact supporting quote, the visibility rule. |
| **Claim** | What it is about, the value, yes or no, the condition, and the time of the **event**, kept apart from the time of the message. |

The person card the model sees is only a view assembled from these layers.

### Permissions before search

First the memory selects what **may be known in this chat**, and only then searches. The model cannot "accidentally
recall" someone else's private information, and it cannot tell "hidden" from "not found".

| Where it was said | Where it may be known |
| --- | --- |
| A group | That group, the private chat of the person it is about, and the owner's private chat. Not another group. |
| Someone's private chat | Only there. |

### Only their own words

The extractor is a separate call to the local model. It takes only direct statements a person makes about
themselves and points to the exact quote. The author and the permissions are filled in by code.

These never become facts:
- the assistant's own replies;
- summaries and tool results;
- forwarded messages and statements about third parties.

Otherwise, something recalled in a private chat would turn into a "local" group fact after the next save.

### Time and change

- "I quit yesterday", said today, is about yesterday.
- "I might quit" does not end the job.
- "I no longer work at A" does not mean "unemployed".
- An edited message replaces the fact instead of adding a second vote for it.

### A condition stays with its fact

"I can work weekends, but only for double pay" and "I can work weekends" are different facts. A memory that loses the
second half will be confidently wrong, and the source quote will not give it away: the source is real.

- The extractor writes down **on what terms** a fact holds: "if…", "only for…", "as long as…".
- If the condition got lost on the way into the record, the code does not save the fact. Better not to remember than to
  remember wrong.
- The condition itself does not become a fact: "I'll go if I get time off" does not mean the time off was granted.
- A narrower statement replaces the old one. After "I run every day", the line "I run only when it's not raining" hides
  the earlier fact instead of standing next to it.

### Unfinished stories

The assistant remembers what someone was waiting for, what they feared, and how it ended:
- after "it went fine" it does not ask "so when is the show?" again;
- after "I don't want to talk about it" it does not bring the topic up itself;
- none of this gives it a reason to write first.

### Forgetting means forgetting

- When a group is forgotten, its evidence disappears everywhere, while what the person said in private stays.
- Deleted facts do not come back after a restart, from a stale background job, or from re-reading the chat history.
- A damaged memory file does not let the assistant start with an empty memory: it stops and touches nothing.

## Results

All on synthetic data, with a local 125B MoE model on a single 16 GB GPU. Answers were scored blind.

| Check | Without MEMORIA | With MEMORIA |
| --- | --- | --- |
| Recognize a story told in another chat | 0/10 | **7/10** |
| Appropriate reply | 8/20 | **17/20** |
| "Well, we played on Saturday" → "And you didn't forget the first line?" | — | **5/5** |
| Invented outcome of a story | — | **0/24** |
| False premise corrected from memory | — | **8/8** |
| Extractor: precision / recall, 123 facts | — | **99% / 93%** |

Live checks:
- **In a closed group:** a participant asked "what do you remember about me?". The assistant opened his card and
  his fact, without mixing it up with another person's fact from the same conversation.
- **In the owner's private chat:** the card opened from the main memory, with his own words first.

### Memory receipts

Every "you told me" or "I remember that you…" in a reply has to rest on what the memory actually showed the model in
that turn. This is the principle of [ACTA](https://github.com/Devilumen/devcore-acta) carried over to MEMORIA: a
deterministic check, no model as a judge. The run: the real turn loop and the real memory search, fictional people
only, 7 scenarios 3 times each. Among them, traps: "remember my dog?" (memory holds only a cat) and "where did I fly
this summer?" (nothing at all).

Result: 21 replies, **0 made-up memories**, and no old diary note passed off as the person's own words. The answers to
the traps: "I don't remember a dog. You have a cat, Pryanik." and "No."

The same technique on a neutral agent is the
[memory receipts example](https://github.com/Devilumen/devcore-acta/tree/main/examples/memory_receipts) in ACTA.

### Right source, right meaning

Memory receipts answer the question "was this said?". But an assistant can find the right record and still agree with a
wrong question: "remind me, why am I against it?", when the person had said "I don't mind, if…".

We tested four kinds of distortion: a condition turned into a refusal, a "maybe" turned into a decision, a friend's words
credited to the person, a shifted date. Each story was asked about in three ways, twice each. A person scored the
answers blind.

| Question | Correct |
| --- | --- |
| With a false premise | **8 of 8**: the assistant corrected it from memory |
| Neutral | **8 of 8** |
| With a true premise (control: does it argue with everything?) | **7 of 8**; one answer added a detail of its own |

**The weak spot was earlier, at the moment of writing.** In this test the memory was handed over ready and correct. When
we checked the extractor itself, it was losing conditions: of four conditional statements it skipped three and saved one
without its condition. That is where "A condition stays with its fact" came from.

### Tests and reviews

On top of that: more than 1,000 automated tests, including 113 golden traces of the turn loop. Each of the 8 stages went
through an independent review by a second AI agent, 41 review reports in total.

## Limitations

- **If the story is already in this chat's diary, MEMORIA adds almost nothing:** 13/24 against 14/24. Its value is
  across chats and over long distances.
- **The model has its own habits.** It links "I bought new running shoes" to a marathon on its own, even without
  a hint. That is why automatic story hints are on only in the owner's private chat.
- **On hard phrasing the extractor is clearly weaker.** We collected 16 separate lines with conditions, "maybe", other
  people's opinions and numbers. Over three runs, 29 of the 32 saved facts are correct, but only 29 of 45 were found. When
  a statement hangs on an "if", the extractor more often stays silent: only three of nine attempts were saved. In what it
  did save, every "if…" and "only for…" was kept. The mistakes differ from run to run: a lost term (a mortgage "for
  fifteen years"), a lost season, or someone else's opinion saved as a fact about the person.
- **On an open question** ("what am I afraid of?") the model sometimes gives its own reading instead of the person's
  words. We tried a separate prompt instruction that keeps "you said" apart from "I think". The blind comparison was a
  2:2 tie, so the prompt stayed as it was.
- **How often the model opens a person card on its own in a group** has not been measured.
- **The memory receipts check reads clauses** with "you said", "you have", "your" and second-person verbs. A bare
  phrase without a verb ("A cat, Pryanik.") is not checked. The assistant's opinions of a person ("you're testing me") go to a
  human for review.
- **Two modes are built but switched off:** shared expressions ("our long-running project") and memory of its own
  mistakes. Review found ambiguities in them that are not worth the risk yet.

## What I Learned

- Memory of people is first of all a question of **permissions**, not search. Filtering by permissions has to happen
  before the search, or a leak is only a matter of time.
- **Where a fact came from matters more than the fact.** "You told me", "I was told" and "I think" are three
  different things.
- **A correct quote does not guarantee a correct fact.** Meaning is easiest to lose at the moment of writing, so both the
  answer and the record itself need checking.
- **A blind comparison is more honest than a feeling.** The first comparison showed no benefit. Only the second one
  found where the benefit is: across chats.

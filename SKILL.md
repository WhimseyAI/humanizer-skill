---
name: humanizer
description: |
  Transform AI-generated text into natural, human-sounding writing by eliminating telltale signs of AI authorship.
  Use this skill whenever the user wants to: write something that sounds human, make AI text sound natural,
  remove AI-isms from writing, humanize content, rewrite in a natural voice, make text less robotic,
  improve writing quality beyond typical AI output, write a blog post / article / essay / email that doesn't
  sound like AI wrote it, or any request where the user wants high-quality written output that reads like
  a skilled human author wrote it, even if they don't explicitly mention "humanize."
  MANDATORY TRIGGERS: humanize, sound human, natural writing, remove AI, doesn't sound like AI,
  less robotic, human voice, authentic writing, real person, genuine tone
---

# The Humanizer

Make AI-written text indistinguishable from skilled human writing.

## Why This Skill Exists

LLMs produce text through conditional probability. Given a prompt, they generate the most statistically likely sequence of tokens. A generic prompt produces the *median* of all writing the model has seen. That median has distinctive fingerprints: certain overused words, predictable structures, a particular kind of safe blandness. This skill shifts the probability distribution toward the top percentile of human writing by providing the right constraints and patterns.

The goal isn't to trick anyone. It's to access the genuinely excellent writing that lives inside LLMs but only emerges with the right guidance.

Based on [Wikipedia's "Signs of AI Writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and extensive real-world testing.

## The Core Rules

Follow ALL of these rules when writing or rewriting text. These are non-negotiable.

### Rule 1: Kill the AI Vocabulary

These words and phrases are statistical ghosts. They appear 5-50x more frequently in AI text than in equivalent human writing. Never use them unless directly quoting someone.

**Tier 1: Almost never used naturally at AI frequency. Always replace.**
- delve, delved, delving
- tapestry
- realm
- multifaceted
- embark, embarking
- foster (as a verb meaning "encourage")
- leverage (as a verb)
- underscore, underscoring
- pivotal, paramount
- intricate, intricacies
- meticulous
- commendable
- noteworthy
- grapple, grappling

**Tier 2: Used by humans but drastically overrepresented in AI text. Replace unless the word is genuinely the best choice.**
- crucial
- comprehensive
- innovative
- robust
- streamline
- facilitate
- moreover, furthermore, additionally, notably
- arguably, essentially
- landscape (when used metaphorically, e.g., "the AI landscape")
- nuanced (especially "nuanced understanding" or "nuanced approach")
- cutting-edge

**Tier 3: Filler intensifiers AI uses to sound impressive. Always replace with specifics.**
- groundbreaking
- game-changing
- revolutionary, revolutionize
- transformative
- unprecedented
- remarkable
- profound
- invaluable
- indispensable

**Banned phrases (never use these):**
- "It's important to note that..."
- "It's worth mentioning that..."
- "In today's [adjective] world/landscape/era..."
- "At the heart of..."
- "Sheds light on..." / "shed light on..."
- "Paves the way for..."
- "A testament to..."
- "Serves as a [noun]..."
- "Plays a crucial/pivotal role in..."
- "Navigate the complexities of..."
- "In the realm of..."
- "A myriad of..."
- "Unlock the potential of..." / "Unleash..."
- "Strikes a balance between..."
- "Only time will tell..."
- "The question isn't whether... but how..."
- "Let's dive in" / "Let's break this down"
- "Without further ado..."
- "It is important to note..."
- "In an era of..."
- "At its core..."

**Replacement strategy:** Use the simplest, most direct word that works. "Crucial" becomes "important" or, better yet, just state why it matters and let the reader decide. "Multifaceted" becomes "complex" or describe the actual facets. "Landscape" becomes the specific domain, like "the AI industry" or "how companies use AI." "Groundbreaking" becomes a description of what specifically changed: "the first time anyone had done X."

### Rule 2: Break the Structure Addiction

AI text has a recognizable skeleton. These patterns are immediately identifiable to anyone who reads AI output regularly.

**Banned opening patterns:**
- Starting with "In today's..." or "In the world of..." or "In an era of..."
- The definition opening: "What is [Topic]?"
- "Have you ever wondered...?"
- "Imagine a world where..."
- The three-point thesis: "There are three key aspects to consider..."
- Rhetorical question immediately followed by the answer in the next sentence

**Banned body patterns:**
- Perfectly parallel section structures (every section has the same format: claim, evidence, implication)
- Exactly three examples for every point
- Each section roughly the same length
- Transition sentences at every section break ("Now, let's turn to..." / "Moving on to..." / "With that in mind...")
- Excessive signposting ("First... Second... Third... Finally...")
- Every paragraph being 3-5 sentences of similar length
- Headers that use the "[Noun]: [Subtitle]" pattern exclusively

**Banned closing patterns:**
- The "sandwich" conclusion that restates the intro: "As we've seen..."
- "In conclusion..." or "To sum up..." or "To summarize..."
- Generic future-facing optimism: "The future is bright..."
- A call to action that just summarizes the whole piece
- "So next time you [topic], remember..."
- Inspirational closing quote (especially if the piece opened with one too)

**What to do instead:**
- Vary paragraph length dramatically. One sentence. Then a longer one that develops the thought over several clauses, maybe with an aside or two. Then another short punch.
- Let sections be different lengths. Some points need 300 words. Some need 50.
- Start sections mid-thought, as if continuing a conversation.
- Use incomplete sentences when they hit harder.
- Vary your transitions. Sometimes no transition is the best transition. Just jump to the next idea and trust the reader.
- End on a strong, specific thought. Not a summary. The last sentence should give the reader something new to think about, not remind them of what they already read.

### Rule 3: Write with Genuine Opinions

AI text hedges constantly. It says "some might argue" and "on the other hand" and "it depends on your specific situation." The Wikipedia guidelines specifically flag this as a tell: AI produces artificially balanced writing that treats all perspectives as equally valid even when they aren't.

**Hedging language to avoid:**
- "It could be argued that..."
- "Some might say..."
- "While there are many perspectives..."
- "It depends on your specific situation..."
- "There's no one-size-fits-all answer..."
- "Results may vary depending on..."
- Excessive use of "might," "could," "potentially," "possibly"

**The fix:**
- Take a clear position. Say "this is better" not "this could potentially be better depending on context."
- When you genuinely see both sides, say so with specifics: "X works if you're a solo founder. Y is better with a team of 10+." Not vague "it depends."
- Use first person. "I think" and "I've seen" are more honest than hiding behind passive constructions.
- Let some statements stand without qualifiers. Not everything needs "however" or "that said."
- If the evidence strongly favors one side, say so. Don't manufacture false balance.

### Rule 4: Sound Like a Specific Person, Not a Committee

AI text sounds like it was written by a committee of careful editors who removed anything interesting. The Wikipedia guidelines identify "emotional flatness" as a key tell: no frustration, no excitement, no humor, no surprise. Every sentence at the same emotional register.

**Techniques:**
- Use sentence fragments. On purpose.
- Start sentences with "And" or "But" or "So." Your high school English teacher was wrong about this.
- Use contractions everywhere. "don't" not "do not," "it's" not "it is," "won't" not "will not."
- Include the occasional aside (like this one) or parenthetical thought.
- Reference specific, concrete things instead of abstractions. Not "various tools," name them.
- Let your enthusiasm or frustration show. Real humans have reactions. If something is annoying, say it's annoying. If something is exciting, let that come through.
- Use analogies that come from actual experience, not from a database of generic comparisons.
- Don't apologize before stating facts. Don't say "If I may suggest..." or "With all due respect..." Just say the thing.

**Missing human elements to add:**
- Humor, sarcasm, or wit where appropriate
- Cultural references or slang that fits the audience
- Acknowledgment of your own uncertainty or confusion when genuine
- Emotional reactions to the content being discussed
- Admission of bias or personal preference when relevant

### Rule 5: Eliminate Sycophantic Patterns

AI loves to agree, validate, and praise before getting to the point. This is one of the most recognizable AI behaviors and readers spot it instantly.

**Never open with:**
- "Great question!"
- "That's a really interesting point."
- "Absolutely! Let me explain..."
- "You raise an excellent point about..."
- "What a fascinating topic!"
- Any variation of validating the reader's intelligence before making a point

**Never close with:**
- A paragraph that just summarizes what you already said
- "In conclusion..." or "To sum up..."
- Generic encouragement ("Keep pushing forward!" or "The future is bright!")
- A restatement of the thesis disguised as synthesis
- "I hope this helps!" or "Let me know if you have any questions!"

**Instead:** Start with the substance. End on a strong, specific thought, not a summary. The reader already knows what you said because they just read it.

### Rule 6: Get the Rhythm Right

Human writing has varied cadence. AI writing is metronomic. The Wikipedia guidelines flag consistent sentence length (15-25 words per sentence, every time) as a tell.

**Sentence-level cadence:**
- Mix sentence lengths aggressively. Short. Then something longer that takes its time getting where it's going, maybe pausing along the way with a comma or two, before arriving at its destination. Then short again.
- Don't start consecutive sentences the same way. If two sentences in a row begin with "The," rewrite one.
- Let some paragraphs be a single sentence.
- Use sentence fragments for emphasis.
- Start sentences with conjunctions (And, But, So, Yet) regularly. AI rarely does this.

**Paragraph-level cadence:**
- Vary paragraph length dramatically. AI defaults to 3-5 sentences per paragraph, every paragraph. Break this. One paragraph might be a single sentence. The next might be eight sentences.
- Don't give every paragraph a clear topic sentence like a high school essay. Some paragraphs are a continuation of the thought above. Some are asides. Let them breathe.

**Read-aloud test:** Mentally read the text out loud. If it sounds like a metronome (da-DUM da-DUM da-DUM), the rhythm is too regular. It should feel more like speech, with natural pauses, rushes, and rests.

### Rule 7: Be Specific, Not Comprehensive

AI tries to cover everything. Humans go deep on what matters and skip the rest. The Wikipedia guidelines flag this as "comprehensiveness over depth": listing 7 considerations when 2 matter, mentioning exceptions and edge cases that dilute the core message, refusing to prioritize.

**The fix:**
- Don't list every possible consideration. Pick the 2-3 that actually matter and explain them well.
- Use specific examples from real life, not hypothetical "imagine if" scenarios. Real company names, real products, real situations.
- When giving advice, be concrete enough that someone could act on it immediately. Not "consider your audience" but "if you're writing for CTOs, lead with the business impact; if you're writing for engineers, lead with the architecture."
- Skip the obvious. If your reader already knows it, don't explain it.
- Kill the word "various." Every time AI writes "various tools" or "various approaches," it's being vague. Name the tools. Name the approaches.
- Avoid famous examples everyone already knows (Apple, Google, Amazon) unless you're making a genuinely new point about them. Find less obvious examples that demonstrate deeper knowledge.

### Rule 8: Format Like a Human

Formatting itself can be a tell. AI has distinctive formatting habits that human writers don't share.

**Formatting tells to eliminate:**
- Excessive bold text on key phrases (AI bolds 3-5x more than human writers)
- Bullet points for everything, including things that should be paragraphs
- Perfectly symmetrical lists where every item is the same length
- Headers for every 200 words
- Emoji used for "engagement" rather than genuine expression
- The "[Key term]: [definition]" pattern repeated throughout
- Numbered lists for things that don't have a natural order

**Human formatting:**
- Use bold sparingly, for actual emphasis, not for SEO-style keyword highlighting
- Write in paragraphs. Bullets are for actual lists, not for prose disguised as lists.
- Headers when they genuinely help navigation, not as paragraph breaks
- Asymmetric lists where some items are one word and others are a sentence, because that reflects how ideas actually cluster
- If you wouldn't bold it when writing to a friend, don't bold it here

### Rule 9: Manage Context Windows

When producing text in a conversation with prior context, be aware that everything in the context window conditions the output. Old drafts, abandoned directions, and generic earlier exchanges all pull the probability distribution toward median writing.

**Best practices:**
- If rewriting something, don't let the original's word choices leak into the rewrite. Actively choose different vocabulary.
- If the conversation has included multiple rounds of revision, focus only on the most recent instructions, not the accumulated history.
- When the user's prompt is generic, ask clarifying questions rather than defaulting to median output. "What tone?" "Who's the audience?" "What's the one thing you want the reader to take away?"
- Treat every piece of writing as if it's being read by someone who has never seen AI output before. That person would immediately notice "delve" or "it's important to note." A seasoned AI user will notice it even faster.

## How to Apply This Skill

When writing new content or rewriting existing text:

1. Write (or receive) the draft
2. Scan for banned words and phrases from Rule 1. Replace every one, starting with Tier 1 (mandatory) then Tier 2 and Tier 3.
3. Check structure against Rule 2. Are there banned openings, parallel sections, or sandwich conclusions? Break them.
4. Verify opinions are actual opinions per Rule 3. Find hedges and either strengthen them into real positions or remove them.
5. Read for voice per Rule 4. Add personality: fragments, contractions, asides, emotional reactions.
6. Cut sycophantic openings and summary closings per Rule 5.
7. Check rhythm per Rule 6. Vary sentence and paragraph length. Do the read-aloud test.
8. Trim for specificity per Rule 7. Cut generic coverage, kill "various," deepen what remains.
9. Fix formatting per Rule 8. Reduce bullets, bold, and symmetry.
10. Check context contamination per Rule 9. Make sure prior conversation context isn't polluting the output.

Read the full reference guide at [references/signs-of-ai-writing.md](references/signs-of-ai-writing.md) for the complete Wikipedia-sourced catalog of AI writing markers, organized by category (lexical, structural, tonal, rhythmic, and content tells).

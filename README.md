# From EMR to AMR

**Let doctors be doctors.**

*On the tension between consistency and flexibility, the importance of narrative, and the curious specificity of duck-related injuries.*

Doug Horner · December 27, 2026

## What goes into an eSheet, and what comes out?

Ask three patients how much sleep they’ve averaged per night over the past week. All three say **four hours**. Now let them finish.

> “I’m exhausted. I’d give anything to sleep.”

> “Four hours is plenty! I’ve started three companies since Tuesday.”

> “My wife has dementia. I’m afraid she’ll wander out of the house if I fall asleep.”

Three identical numbers. What would you ask each patient next?

An **eSheet** is a tool for building a clinical routine and deciding how rigorously to enforce it. You decide what deserves a gentle reminder, what requires an answer, what the computer should calculate and where you’d like room to tell the story.

*Why “eSheet”? Think electronic sheet. The name owes a debt to two old friends from the paper chart. In the emergency department, a [T Sheet](https://smrj.scholasticahq.com/article/5126-trauma-dictations-in-the-emergency-department-a-quality-improvement-patient-safety-project) prompted us to ask the right questions for the presenting complaint. On a [flow sheet](https://secwww.jhuapl.edu/techdigest/content/techdigest/pdf/V04-N02/04-02-Blum.pdf#page=7), we could run a finger across the page and see what had changed.*

**What goes in?** You supply the routine. The chart can supply prior answers. The patient brings a story. You bring your observations, measurements and clinical judgment.

**What comes out?** During the visit, perhaps a score or a reminder to ask one more question. Afterward, a readable note linked to the individual observations you chose to capture. The **4** can go on a graph. The reason for it stays in the story. Both travel in the same document.

**Why bother?** Let doctors be doctors. Let the computer do the arithmetic and as much of the clerical work as possible. Give the next clinician enough of the story to take good care of the patient. Documentation sufficient for reimbursement is the floor. Excellent care and coordination are the point.

We’re working toward what we call an **agentic medical record (AMR)**. We want an assistant that can search a million encounters and still bring us back to the sentence that explains why one man is afraid to fall asleep.

*What makes an EMR “agentic”? Ask an AI assistant to find the last three visits where we discussed sleep and show us what the patient said. Give it the tools to do that work on our behalf and it becomes our agent.*

## We split the ducks and lump the grief

In 1855, [Hewett Watson wrote to Charles Darwin](https://www.darwinproject.ac.uk/view/letters/DCP-LETT-1740) about two factions of botanists. The *lumpers* grouped similar plants together. The *splitters* gave the differences more weight. Depending on whom you asked, you might count 60,000 species of vascular plants or 300,000. Same planet.

Medicine has its share of both. Consider the trouble we’ve gone to in [ICD-10-CM](https://www.cdc.gov/nchs/icd/icd-10-cm/index.html) to establish [exactly what the duck did](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Publications/ICD10CM/2027/icd10cm-tabular-2027.pdf#page=1918).

| Code | External cause |
| --- | --- |
| W61.61XA | Bitten by duck, initial encounter |
| W61.62XA | Struck by duck, initial encounter |
| W61.69XA | Other contact with duck, initial encounter |

We’ll leave *other contact with duck* to your imagination.

Now turn to [the page on family circumstances](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Publications/ICD10CM/2027/icd10cm-tabular-2027.pdf#page=2030). These are real codes. The patients are fictional.

### Z63.1 · Problems in relationship with in-laws

> “I wish my mother-in-law would quit calling me every evening.”

> “I wish my mother-in-law would start calling me again. Since my husband died, it’s as though I’ve lost his entire family.”

You’re covering for a colleague. The last entry says, *Mother-in-law no longer calls.* Is the patient doing better?

### Z63.4 · Disappearance and death of family member

Two patients tell you exactly the same thing. “I still leave the porch light on for my son.”

> “He died three years ago. He always teased me about leaving that light on.”

> “He’s been missing for three years. I want him to know we’re still here.”

Add a checkbox for the porch light and you’ll get two checkmarks. You still need the next sentence.

Reducing a story to a code is [**lossy**](https://developer.mozilla.org/en-US/docs/Glossary/Lossy_compression). Years from now we can go back to the narrative and ask a question we never thought to put on the form. Try getting the porch light back out of Z63.4.

## What did “yes” mean?

Now take an **uncoded** entry from a chart.

> `Hears voices: Yes`

Yes to which question?

- **At an ENT visit** — “With your hearing aids in, can you hear the people talking at the next table?”
- **During a psychiatric interview** — “When you’re alone, do you ever hear a voice calling your name when no one is speaking?”

The sign on the office door gives us a clue. The question tells us what the answer meant. Lose the question and a comment about a hearing aid can sound like a report of hallucinations by the time the chart gets across the hall.

*In 1998, [James Cimino published his desiderata for medical vocabularies](https://pmc.ncbi.nlm.nih.gov/articles/PMC3415631/#S4). Desiderata is Latin for “things desired.” One item on his wish list, concept orientation, calls for each term to have one clear meaning. Another asks us to [preserve the context](https://pmc.ncbi.nlm.nih.gov/articles/PMC3415631/#S12) in which we use it.*

“Hears voices” on its own fails that first test. Give it a yes/no box and we’ve made the ambiguity easier to count. Give each question its own place on the eSheet, keep the wording with the answer and leave room for what the patient says next.

## How much structure do you want?

Think of an eSheet as a checklist you get to write. If you just rolled your eyes at the word *checklist*, you belong on the design committee.

One of the pauses on the [WHO Surgical Safety Checklist](https://www.who.int/teams/integrated-health-services/patient-safety/research/safe-surgery/tool-and-resources) occurs before the patient leaves the operating room. The timing is part of the genius of the thing. The team can still do something about an omission.

That memory aid alone can justify an eSheet, even if it never produces a single coded observation. We leave the choice of what to structure and what to narrate up to you.

When we count patients averaging four hours of sleep, we’re lumpers. When we ask what keeps them awake, we’re splitters. We can be both before lunch.

Consider the sleep section of a psychiatric follow-up.

| What the eSheet should do | What that looks like for our caregiver |
| --- | --- |
| Prompt us to ask about sleep | A reminder that can disappear from the finished note |
| Track sleep across visits | Patient’s estimate over the past week, **4 hours per night** |
| Keep the patient’s words | “I’m afraid she’ll wander out of the house if I fall asleep.” |
| Leave room for clinical formulation | Concern about his wife’s safety may be limiting his opportunity to sleep. |

*We call the 4 a “discrete observation” because we can retrieve it on its own. A whole paragraph of developmental history can also have its own place in the record. We get to choose how finely to divide things up.*

## Let the agent follow the checklist

In [WebChart](https://docs.webchartnow.com/features/artificial-intelligence/ozwell-ai-encounter-integrations/), Ozwell can already transcribe a visit and draft sections of the note. You review and confirm those sections before closing the encounter. We want to take that one step further. What if the assistant could check the conversation against the routine you built into your eSheet?

*“Ambient” means the scribe listens in the background. With the patient’s permission, the conversation you were going to have anyway becomes the first draft of the note.*

Imagine how that visit might go.

**Before the visit**, the patient answers a few questions at home, in their own words. We bring forward relevant history for review, with the date and source visible. Last month’s answer shouldn’t masquerade as today’s.

**During the visit**, you follow the conversation wherever your skill and intuition take it. An ambient scribe proposes entries for the eSheet and drafts the note. You add the part a microphone may never hear, including what you observed, what you suspect and why you chose this plan.

**While the patient is still there**, the eSheet helps you review the loose ends. Imagine seeing just these three lines.

> **Sleep** — Did we ask whether someone else can take a turn at night?
>
> **Questionnaire** — One item unanswered. Ask now to complete the score.
>
> **Follow-up** — We discussed a referral. Who will make sure it happens?

Once the answers are in, the [scoring rule](https://esheet.mieweb.org/docs/schema-format/#options) does the arithmetic. You can inspect the inputs, compare the result with the previous score and accept, correct or reject the scribe’s suggestions. A blank answer stays blank. Silence is a poor substitute for “no.”

**An ambient scribe helps us remember what was said. An eSheet can help us remember what we forgot to ask.**

## Under the hood

In the [eSheet Builder](https://esheet.mieweb.org/docs/intro/), you write the questions and set the [rules](https://esheet.mieweb.org/docs/conditional-logic/). A rule can make “Why did you stop?” appear only when someone reports stopping a medication. You decide whether answering it is optional or required.

*The “renderer” puts the form on screen and collects answers. Each field has an identifier, a bit like a chart number for a question. Our two questions about hearing voices deserve two different identifiers.*

Our [experimental visit editor](https://ui.mieweb.org/?path=/docs/encounter-orders-encountervisit--docs) gives you four ways to work with the same draft.

| Mode | What you can do |
| --- | --- |
| **eSheet** | Use prompts, enter findings and select codes where they’re useful. |
| **RichEdit** | Write prose. Select a linked value to return to the field that supplied it. |
| **View** | Read the report with unanswered prompts and empty headings out of the way. |
| **Export** | Inspect or download the document, including the underlying answers. |

### How the number stays with the story

Open an exported **MDY** document and you’ll find the form and answers at the top, with the narrative below. Here’s the story behind the alphabet soup.

*[Markdown](https://daringfireball.net/projects/markdown/) took its cues from plain-text email. Think of markup as a note to the typesetter. Write `## Sleep` and those two little marks tell the software to make “Sleep” a heading. This whole article is written in Markdown.*

*[YAML](https://yaml.org/spec/history/2001-06-16.html) started life as “Yet Another Markup Language.” Its authors later settled on [“YAML Ain’t Markup Language”](https://yaml.org/). It describes data in plain text that both people and computers can read. A simplified example from our sleep history looks like this — `hours_per_night: 4`.*

*[MDY](https://github.com/mieweb/templit/blob/main/doc/mdy-specification.md) takes the MD from Markdown and the Y from YAML. Put them in one file and link the “4 hours” in the note to the answer in the form. That’s how we get to have our cake and eat it too.*

In the visit editor, correct the measurement in its field and the linked value in the note follows. Free prose stays prose. Writing “hypertension” in a sentence doesn’t automatically add a coded diagnosis.

**Try it in the [anonymous visit playground](https://ui.mieweb.org/?path=/story/encounter-orders-encountervisit--anonymous-visit).** Hypertension is already in the history. Look at the empty problem list under **Conditions**. Then choose **Vitals → Add vitals set**, enter a fictional **128** and **78**, and switch from **eSheet** to **View**. You’ll see one blood pressure. In **Export**, search for `systolic` and you’ll find the two numbers stored separately in the same reading.

The playground uses an anonymous sample. In practice, WebChart handles storage and signing.

*How does the agent get its hands on the same draft? The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro) gives software a standard way to offer tools to an AI assistant. Our visit editor offers tools to read an answer, update it or check whether required information is missing.*

## A word about the duck

Suppose our office has an eSheet for duck-related mishaps. On Friday, anyone chased around the parking lot by a duck checked *Other*. On Monday, we give *Chased by duck* its own box.

We haven’t touched a single old chart. But Friday’s *Other* and Monday’s *Other* now cover different things. That’s **semantic drift**. The same thing happens when we add *Emotional blunting* to a list of medication side effects. A change in the numbers may tell us something about the menu.

*Cimino had a rule for preserving meaning over time. He called it [concept permanence](https://pmc.ncbi.nlm.nih.gov/articles/PMC3415631/#S5). We can rename a concept, but its meaning has to stay put. That’s the trouble with [catch-all categories like “Other”](https://pmc.ncbi.nlm.nih.gov/articles/PMC3415631/#S9). Their meaning depends on what else was on the menu that day.*

Our two questions about voices need to stay distinct across exam rooms. Our two versions of *Other* need to stay distinct across time.

[eSheet issue 270](https://github.com/mieweb/eSheet/issues/270) proposes saving the exact question, the identity of the selected choice and the version of the list the patient saw. A digital signature would let us verify which version of the form went with the answer. The same write-up explains how a perfectly innocent request for a hamburger can cost you a million dollars.

## From EMR to AMR, with a little help from Q

In the Bond movies, [Q is the quartermaster who equips 007 for the mission](https://www.youtube.com/watch?v=2QXCWW--DlY). At MIE, **we built Q, an agent that helps you create other agents or better equip the ones you already have.**

Suppose we’d like a second pair of eyes before we close a visit. What might we ask Q for?

> “Give us a tactful skeptic. Have it compare today’s draft with our follow-up eSheet. If we’ve missed a question that could change the plan, have it speak up while the patient is still here. Leave the note alone.”

“Tactful skeptic” gives the agent a personality. Comparing the draft with the eSheet gives it a job. With Q, we choose the tools and AI models the agent can use, set a budget and decide where its authority ends. In this case, give it the tools to read the draft and the eSheet. Leave the pen in Q’s drawer.

*Q is also a [component in mieweb/ui](https://ui.mieweb.org/?path=/docs/editors-q--docs). Open the [sample agent form](https://ui.mieweb.org/?path=/story/editors-q--agent-form) and select **Config Editor** to see the instructions in YAML. Yes, we built a form to equip the agent that helps us with our forms.*

Why set a budget? Sending 007 to read a million charts just to count how many people reported four hours of sleep would be a spectacularly expensive use of a secret agent. Give 007 a way to ask the database for the count.

For population questions, individual measurements and coded findings give us a wonderfully useful, occasionally [fuzzy telescope](https://science.nasa.gov/image-detail/m100/). Zoom in until the population is the one person sitting across the desk. **When n = 1, the narrative is king.**

Start with [*The Scale of the Universe 2*](https://www.youtube.com/watch?v=uaGEjrADGPA). We’re partial to this newer tour because it gives a truer sense of proportion at the subatomic scale.

Then spare nine minutes for [*Powers of Ten*](https://www.youtube.com/watch?v=0fKBhvDjuy0), the 1977 classic Charles and Ray Eames made for IBM. Philip Morrison’s narration alone is worth the trip from a picnic in Chicago to the far reaches of the universe and back down to an atom in a sleeping man’s hand.

For WebChart, the trick is the return trip. Can we get from a million sleep histories back to the sentence that tells us why one man is awake?

Ten years from now, someone asks, **“Of the patients who averaged four hours of sleep or less, how many were staying awake to look after somebody else?”** Nobody thought to put *overnight caregiver* on the original eSheet. How would we ask Q to equip an agent for that job?

| The agent’s job | What Q puts in the bag |
| --- | --- |
| Find patients who reported four hours or less and count each person once. | Ask the database to compare the dated answers to the same sleep question. |
| Look for people keeping watch at night, including those who never used the word *caregiver*. | Use [Footnote](https://github.com/mieweb/footnote) to search the notes by exact words and by meaning. |
| Check why this particular patient stayed awake. | Open the original MDY document in WebChart’s document repository and cite the patient’s words about wandering. |
| Help us remember to ask next time. | Add a prompt to the eSheet if the distinction turns out to matter often enough. |

*Think of the index in a vector database as a map of ideas. Each passage gets a set of coordinates. A search for “overnight caregiving” can land near “I’m afraid she’ll wander” even though the two phrases have no words in common.*

*Even [FOOTNOTE](https://github.com/mieweb/footnote#what-is-footnote) is an acronym. It stands for “From [Ozwell](https://ozwell.ai/) Only: Traceable Notes & Observations in Text Evidence.” Ozwell is our AI assistant. The word worth remembering is “traceable.” Ask the agent to show its work and it should take you back to the passage in the chart.*

Search gives us leads. To count reliably we have to check the evidence, look for cases the search missed and keep *unknown* separate from *no*. Even the best agent can’t recover details nobody recorded.

Now zoom all the way back in. At his next visit, our caregiver reports **six hours** a night. He adds, “My wife moved into memory care last month. I still wake up at two and reach over to see if she’s there.”

Imagine clicking the sleep graph and seeing both dated accounts, with the patient’s words and the clinician’s interpretation clearly identified. We can keep the history without photocopying it into every progress note.

**He’s sleeping more. How’s he doing?**

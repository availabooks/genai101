The value comes from your evidence, your judgment, and your revisions.

Output from AI is generated quickly, and often at no cost to you. If AI output is free and cheap, what makes it valuable? Your input:

- evidence
- judgment
- taste
- revisions

These are the important parts that turn AI output from slop into a meaningful document that can help you land your next job, or communicate an important idea.

Generative AI predicts useful responses from patterns in data. It can draft, reorganize, compare, question, and simulate. It can also sound confident while being wrong. For career work, that means AI should never be the source of your employment history, credentials, dates, accomplishments, or references.

In this chapter, I am introducing you to the simple way to create high-quality text from AI.

## The five-step loop

Use this loop every time you ask AI for career writing. The resume, job-posting, interview, and visual projects later in this book all run the same five steps. When a draft is weak, return to the step that failed: a missing reader, a missing fact, a format you cannot check, or a revision with no direction.

1. **Define the deliverable.** Name the audience, purpose, format, and success criteria.
2. **Provide only relevant facts.** Give the tool a fact bank, job posting, or draft—never ask it to invent your story.
3. **Draft in a constrained format.** Request a table, outline, short paragraph, or a fixed number of bullets.
4. **Verify every claim.** Compare the output against your source material and current authoritative sources.
5. **Revise with direction.** Explain what is inaccurate, vague, too formal, repetitive, or unlike your voice.

### Define the deliverable

Name four things before you ask for a draft.

- **Audience.** Who will read this, and what do they already know?
- **Purpose.** What should they understand or do after reading?
- **Format.** A table, an outline, six bullets, a short summary, or another shape with a size limit.
- **Success criteria.** How will you decide the draft is worth keeping?

Write those four answers as one sentence you can paste into the chat. A hiring manager for a retail supervisor role needs six resume bullets, each under 20 words, that show verified customer and team results. That sentence is the deliverable. It tells the tool who the writing is for, what job the writing must do, and how large it may be.

> **Prompt:** Help me define the deliverable before we draft. Ask one question at a time about audience, purpose, format, and what good looks like. Do not draft until I have answered all four.

You are done with this step when you can point to the reader, the job the text must do, the shape it will take, and the test you will use on the result.

### Provide only relevant facts

Give the tool a fact bank, the job posting, or a draft you already wrote. Include the dates, titles, tools, and results you can defend. Leave out history this reader does not need. Leave out anything you are not allowed to share: other people's private details, internal numbers, and account or login information.

If a metric or detail is missing, the model should ask you for it. A missing number stays a question. The model fills gaps with likely-sounding text, and likely-sounding is not the same as true.

> **Prompt:** Here is my fact bank for this task. Use only these facts. If a claim would need a date, metric, title, or tool I did not provide, ask me. Do not fill the gap. Facts: \[paste sanitized fact bank\].

You are done with this step when every fact in the chat is one you can point to in your notes.

### Draft in a constrained format

Request a table, an outline, a short paragraph, or a fixed number of bullets. A constraint gives you a small surface to check. Six bullets with a length limit are easier to verify than a full page the model chose on its own.

Match the format to the deliverable from step 1. An evidence map is a table. A summary has a word limit. Interview practice is one story at a time. The same rule applies throughout the book: ask for the shape you intend to keep.

> **Prompt:** Using only the facts I confirmed, draft \[format\] for \[audience\]. Stay inside these limits: \[number, length, or sections\]. Put anything you cannot support in a separate Questions list.

You are done with this step when the output matches the format you asked for, and unsupported items appear as questions.

### Verify every claim

Read the draft against your source material. For a fact about an employer, a date, a tool, a credential, or the outside world, check a current authoritative source as well: the posting, the organization site, or your own records.

Mark each claim before you keep it.


| Claim in the draft | My source                     | Status        |
| ------------------ | ----------------------------- | ------------- |
|                    | Fact bank, posting, or record | Confirmed     |
|                    | Missing                       | Ask or remove |


A confident sentence is still unverified until you can point to the source. Keep the confirmed lines. Turn the rest into questions, or delete them.

You are done with this step when every remaining claim has a source you would be willing to show someone.

### Revise with direction

Tell the model what to change, and name the problem: inaccurate, vague, too formal, repetitive, or unlike your voice. This is where your taste shows up. You decide which sentence sounds like you, which detail belongs near the top, and which variation is worth keeping. One direction at a time lets you see what moved. "Make it better" produces another generic draft.

> **Revision prompt:** Revise the draft with this direction only: \[what is inaccurate, vague, too formal, repetitive, or unlike my voice\]. Keep every confirmed fact. Do not add new claims. If a fix needs a fact I have not given you, ask.

Read the revision aloud. If it introduced a new claim, return to step 4. If it still misses the audience or the format, return to step 1. The loop is finished when the text passes your success criteria and still sounds like something you would say.

### Run the loop on one bullet

Here is one pass, small enough to finish in a few minutes. The same sequence scales up to a full resume in the next chapter.

**Deliverable.** One bullet for a grocery team-lead posting, under 22 words, for a hiring manager who skims the first half of the page. Success looks like a specific action the notes can support.

**Facts.** Shift supervisor, 2023–2024. Opened and closed the store twice a week. Trained two new cashiers.

**Draft.** One bullet, strong verb, under 22 words, using only those facts. Questions go in a separate list.

**Verify.** "Trained two new cashiers" is in the notes, so it stays. If the draft adds "reduced wait times," that line is not in the notes, so it comes out.

**Revise.** "Shorten this and keep my plain voice. Do not add a result I did not give you."

Paste the prompt, press Return, and read the reply against the notes. In this run, "trained two new cashiers" matches the facts. "Led shifts" does not appear in the notes, so that verb comes out or you rewrite the line yourself.

![A constrained prompt in Meta AI, and the one bullet it returned.](images/meta-one-bullet.png){#fig:meta-one-bullet width=420}

A finished bullet from that pass might read: "Opened and closed the store twice a week and trained two new cashiers." You can defend every word. That is the standard for the longer documents later in the book.

## A useful division of labor

The loop works when you keep the decisions that belong to you. AI can speed up the work around those decisions. It can ask, arrange, compare, and rehearse. You still decide what is true and what gets sent.


| **You own**    | **AI can assist**       |
| -------------- | ----------------------- |
| Truth          | Questions and structure |
| Career choice  | Option comparison       |
| Voice          | Draft variations        |
| Consent        | Editing and critique    |
| Final decision | Practice and rehearsal  |


Truth is steps 2 and 4: the facts you provide and the check you perform. Career choice, consent, and the final decision stay with you after the draft looks finished. Voice is yours; draft variations are material you select from. Consent covers what you paste into a chat and what you allow a document to say about other people.

## A prompt that produces controllable work

A strong prompt usually contains five ingredients: role, goal, context, constraints, and output. Add a verification rule whenever accuracy matters. The sample below is steps 1–3 written as one message.

> **Prompt:** Act as a careful career editor. Help me turn the facts below into resume bullets for \[target role\]. Use only the facts I provide. If a metric or detail is missing, ask a question instead of inventing it. Return \[number\] bullets, each under \[length\], beginning with a strong verb. Facts: \[paste sanitized fact bank\].

- **Role:** careful career editor.
- **Goal:** resume bullets for a target role.
- **Context:** the fact bank you paste.
- **Constraints:** use only your facts, and ask when a detail is missing.
- **Output:** a set number of bullets, each under a length you choose, each beginning with a strong verb.
- **Verification rule:** a missing metric stays a question.

After the bullets arrive, you still run steps 4 and 5. The prompt gathers a draft you can check. You keep anything that survives that check.

## Conclusion

The output is the cheap part. What makes the document yours is the evidence you supplied, the judgment you used when you named the reader and the format, the taste you applied in revision, and the check you ran before anything left your hands.

Carry this loop into the next chapter. You will interview yourself, build a fact bank, and draft a master resume. The model can ask the questions and arrange the page. You remain the source of your work history, your credentials, and the wording you are willing to say out loud.



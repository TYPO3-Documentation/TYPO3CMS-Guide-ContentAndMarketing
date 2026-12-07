.. include:: /Includes.rst.txt

.. _ai-assist-event-report:

====================================
Creating an AI-Assisted Event Report
====================================

TYPO3 people go to events but rarely find the hours to write them up. The whole
community benefits when one or just a few members attend an event. The
`TYPO3 News <https://news.typo3.com>`__ is the right place for these stories,
but writing is the bottleneck for event reports.

This process uses AI with a human-in-the-loop to streamline the writing step.
The process is centered around the event attendee telling about the event
experience to someone who wasn't there. It could be a colleague or a member of
the Content Group, and it is a real conversation, not an interview. The
conversation is transcribed and an AI drafts a first-person report from the
transcript, optionally helped by additional notes, photos, and social media
posts.

Humans stay in the loop at both ends: the attendee checks accuracy, and the
Content Group reviews for style and quality. The report is published under the
attendee's byline.

Little preparation or research should be needed. That's the point.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-event-report-who:

Who Is Involved?
================

* **The host** arranges and leads the conversation, runs the prompt, and tidies
  up the draft. This is usually a Content Group member.
* **The attendee** went to the event, shares their experience, and owns the
  byline.
* **The Content Group** reviews, schedules, and publishes the article.

.. _ai-assist-event-report-steps:

Steps at a Glance
=================

#. **Spot the opportunity.** During or shortly after an event, add a card to the
   `Trello board <https://trello.com/b/QrnBfQyK/typo3-content-this-is-a-public-board>`__
   in *Content in progress*. Anyone can add a card, but it's usually done by the
   Content Group. Adding cards close to the event keeps the pipeline free of
   events months ahead of any action.
#. **Contact the attendee.** Use the standard invitation below, which states up
   front that the conversation will be recorded.
#. **Set up a working document.** Create a Google Doc, link it on the Trello
   card, and collect the event URL, social media posts, and photo details.
#. **Have the conversation.** Plan for 15–30 minutes. Record and transcribe it.
   See :ref:`Record and Transcribe <ai-assist-event-report-transcribe>`.
#. **Run the prompt.** Give the AI tool the transcript and any other materials.
#. **Review the draft.** Resolve the TBDs and work through the gaps list.
#. **Send it to the attendee.** They check the draft for accuracy and approve
   anything said about them or others.
#. **Hand over for editorial review.** Move the card to *Needs review or
   proofreading*.
#. **Publish.** The Content Group takes the card through the remaining stages of
   the publishing pipeline.
#. **Delete the recording.** Once the article is published, delete the
   recording and the transcript.

.. _ai-assist-event-report-before:

Before the Conversation
=======================

.. _ai-assist-event-report-invite:

Invite the Attendee
-------------------

Make recording clear from the first contact. A short, standard message works well:

    Hi [name], I saw you were at [event]. We'd love to share your experience on
    TYPO3 News. Would you have 15–30 minutes for a relaxed conversation about
    it? We record the call so we can draft the article from the transcript, and
    you review everything before it's published, under your name. We delete the
    recording and transcript once the article is published. You can see
    :ref:`the process we follow <ai-assist-event-report>` for turning an event
    into a news article.

.. _ai-assist-event-report-gather-material:

Gather What Already Exists
--------------------------

In the working document, collect:

* **The event URL**, plus any program or session plan pages.
* **The attendee's social media posts** about the event, and posts from official
  TYPO3 accounts.
* **Any photos**, along with the attendee's permission to publish them and the
  license and credit details. See
  :ref:`Images and Licensing <image-licensing>`.
* **Slides or session descriptions**, if the attendee spoke.

.. _ai-assist-event-report-conversation:

Having the Conversation
=======================

Keep it relaxed. Start by explaining what you're doing and what happens next,
then ask for consent to record before you press the button.

You don't need to cover everything. The event website and social posts can
carry the factual sections. The conversation only has to supply the personal
ones.

.. _ai-assist-event-report-transcribe:

Record and Transcribe
---------------------

Many video call tools can record a call and create a transcript
automatically. You can also record the call and use a separate transcription
tool afterward. If you don't have one available, the Content Group can help
with transcription.

Once the article is published, delete the recording and the transcript.

.. _ai-assist-event-report-questions:

Tailor the Questions
--------------------

Treat the list below as a starting point. Before each conversation, adapt it
to the event and the person: drop questions that don't fit, and add ones
prompted by their social posts or role.

* Was this your first time, or do you go every time?
* Why did you attend? How did you feel going in?
* What were your expectations, and were they met?
* What were the high points? Any low points, surprises, or challenges?
* Did you speak? What about, and how did it go? Ask for the session
  description and slides.
* For sprints: What was the goal and was it achieved? If someone reads this
  next week, what can they do with the work right now?
* What was the social side like: food, evening events, the city?
* What can TYPO3 learn from this, whether for the product, community,
  project, or governance? This is often the most important question.
* Would you recommend it? What should readers do next: attend next time, or
  find an event near them?

.. _ai-assist-event-report-wrap-up:

Before You Wrap Up
------------------

* **Confirm the names**, and spelling of any names mentioned. The AI can also
  help find names in the event program.
* **Ask about photos**, if you haven't already.
* **Let them know the next steps** — you will draft the article and send it to
  them for review. They are allowed to change *anything*.

.. _ai-assist-event-report-pre-prompt:

Before You Prompt
=================

.. _ai-assist-event-report-ready-materials:

Get Your Materials Ready
------------------------

#. **Download the transcript** as a text file.
#. **Check the transcript** for any garbled names and technical terms.
#. **Attach the transcript** to the same message as the prompt.
#. **Open the working Google Doc** that contains your notes, the social content,
   and the event details and URL.

.. _ai-assist-event-report-ai-setup:

Set Up Your AI Tool
-------------------

Choose a model that reasons longer. It's slower, but the writing is better.
Code-centric models are usually not good writers.

Check whether your tool can fetch web pages. The prompt asks it to read the
event website, the example articles, and the TYPO3 style guides. If it can't,
save those pages as PDFs, Markdown, or HTML and attach them with the transcript.

.. _ai-assist-event-report-example-articles:

Choose Example Articles
-----------------------

Pick two or three that match your event type to include as examples in the
prompt.

.. _ai-assist-event-report-example-articles-typo3:

Published Examples of TYPO3-Hosted Event Reports
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* `What the First TYPO3 North American Summit Looked Like Through American Eyes <https://news.typo3.com/article/the-first-typo3-north-american-summit>`__
* `The Next Wave of TYPO3 <https://news.typo3.com/article/the-next-wave-of-typo3>`__
* `Event recap: TYPO3 Camp London 2025 <https://news.typo3.com/article/event-recap-typo3-camp-london-2025>`__
* `Recap: TYPO3 Surfcamp 2025: Code, Community & Catching Waves <https://news.typo3.com/article/recap-typo3-surfcamp-2025>`__

.. _ai-assist-event-report-example-articles-sprint:

Published Examples of TYPO3 Sprint Reports
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* `Getting TYPO3 v14 Over the Finish Line: Our Week at the Rosenheim Code Sprint <https://news.typo3.com/article/getting-typo3-v14-over-the-finish-line-our-week-at-the-rosenheim-code-sprint>`__
* `Report from the TYPO3 Code Sprint in Geneva <https://news.typo3.com/article/report-from-the-typo3-code-sprint-in-geneva>`__
* `Recap: TYPO3 Marketing Team Sprint Q4 2025 <https://news.typo3.com/article/recap-typo3-marketing-team-sprint-q4-2025>`__
* `Report from the Best Practices Remote Day September 2025 <https://news.typo3.com/article/report-from-the-best-practices-remote-day-september-2025>`__

.. _ai-assist-event-report-example-articles-external:

Published Examples of External Events That TYPO3 Attended
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* `TYPO3 Prominence at e-Governance Conference in Estonia <https://news.typo3.com/article/typo3-prominence-at-e-governance-conference-in-estonia-2025>`__
* `Report From the eGovernance Conference in Tartu, Estonia <https://news.typo3.com/article/report-from-the-egovernance-conference-in-tartu-estonia>`__
* `Our Adventure at CloudFest Hackathon 2025 With TYPO3 <https://news.typo3.com/article/our-adventure-at-cloudfest-hackathon-2025-with-typo3>`__
* `Report From the EMPAMOS Barcamp and Networking Event in Nuremberg 2023 <https://news.typo3.com/article/report-from-the-empamos-barcamp-and-networking-event-in-nuremberg-2023>`__
* `Being TYPO3 at the Transform Africa Summit, 2023 <https://news.typo3.com/article/being-typo3-at-the-transform-africa-summit-2023>`__
* `Being TYPO3 at DMEXCO 2022 <https://news.typo3.com/article/being-typo3-at-dmexco-2022>`__
* `Memories From FOSDEM 2024 — an Interview With Oliver Bartsch <https://news.typo3.com/article/memories-from-fosdem-2024-an-interview-with-oliver-bartsch>`__

.. _ai-assist-event-report-example-fill-in:

Fill In and Use the Prompt
--------------------------

#. Replace the text in curly braces at the beginning of the prompt. The event
   details and the author are required. If you are short on time, you can
   leave out the example articles.
#. Paste the prompt into your AI tool.
#. Attach the transcript and any other supporting material.

.. _ai-assist-event-report-prompt:

The Prompt
==========

..  code-block:: markdown

    Event name: {{Official name}}
    Event URL: {{https://...}}
    Event type: {{External event / TYPO3 event}}
    Author (byline): {{Full name, plus any roles relevant to the event}}

    Example articles for tone (optional):
    - {{link}}
    - {{link}}

    Source material:
    - Conversation transcript (required): {{attach}}
    - Attendee's social media posts (optional): {{attach}}
    - Host's notes (optional): {{attach}}

    You are helping a TYPO3 community member write an event report for the TYPO3
    news hub at news.typo3.com, to be published under the attendee's byline in
    the Personal Stories and Opinions category (https://news.typo3.com/categories/personal-stories-opinions).

    Despite the word "report," this is a personal story, not a formal report.
    Don't read "report" as a cue for a longwinded, comprehensive, or
    bureaucratic account that dutifully covers every angle in order. It should
    read like one person telling a colleague about a trip that mattered to them
    — selective, opinionated in places, willing to linger on one good anecdote
    and skip past a dull one entirely.

    Use the event details and source material provided above.

    The conversation transcript is required. If it's missing, ask for it before
    starting. The social media posts and host's notes are optional. Use them if
    they're provided, and don't treat their absence as a gap.

    Use the example articles for tone only. Don't copy their structure or
    phrasing, only their register.

    Before drafting, fetch and read the current versions of these two documents
    (don't rely on prior knowledge of them, they may have changed):

    * Writing Style Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    * Guidelines for News Articles: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/GuidelineForNewsArticles.md

    Also fetch the Event URL page itself, and any program or session-plan page
    it links to. Use these only to verify or supplement factual details the
    conversation doesn't nail down precisely — the official name of the organizing
    group, correct spelling of names the attendee wasn't sure of, exact dates,
    and names/links for sessions or people the attendee mentioned but didn't
    fully identify. Never use these pages to add opinions, quotes, anecdotes, or
    claims about what the event meant to someone — that only ever comes from the
    conversation. Every fact added this way must be flagged in the gaps list as
    "verified from [page]" so it's easy to double-check. If the official pages
    don't confirm something, don't guess.

    # Task

    Write a first-person event report in the attendee's voice, targeting 700–950
    words. Don't unnecessarily pad the text if you lack material to reach the
    target length. Prefer active sentences. Use a personal, narrative style
    throughout.

    Use subheadings (H2-level) to break up the piece — published examples on
    news.typo3.com consistently use them. Write each one by summarizing what its
    section is about, then phrasing it the way the author would have liked to
    put it: a sharper, more quotable version of their point. Don't repeat a
    phrase that already appears in the section's body, and don’t use the
    checklist label itself. Read together, the subheadings should work as a
    quick outline of the article. "An Agenda Written by the Room" and "Old
    Hands, New Faces" are the model — not "Highlights" or "The TYPO3 Angle." If
    there are multiple subheading alternatives for one section and choosing the
    best one is hard, leave the choice up to the editor: put them all in,
    separated by a slash.

    **Reader:** a TYPO3 community member who did not attend and has never heard of this
    event. They want to know what happened, what it means for TYPO3, and whether
    they should care about this event in future.

    **Content checklist** (reorder, merge, or drop items where the material supports
    it):

    Each fact or topic gets one home. If something touches more than one
    checklist item, decide which section it belongs in and only mention it
    there. When it's genuinely unclear which section owns a cross-cutting fact,
    put it wherever it's actually doing work — the section whose point it
    supports or explains — rather than wherever it was first mentioned.

    If you reorder sections for narrative effect — leading with a highlight
    before covering things that happened earlier, for instance — keep the
    underlying events in their true chronological relationship to each other,
    and signpost the jump clearly enough that a reader isn't left guessing what
    happened before what. A highlight from the closing session, told first,
    needs something like "that came right at the end" so it doesn't read as if
    it happened before the warm-up event three paragraphs later.

    1. **Lead.** 30–45 words. No links. Must not repeat or closely echo the
       headline — it should add information, not restate it.
    2. **Event name and description.** Scale, audience, region, central theme.
       Assume the reader has never heard of it. Link the event name to the Event
       URL on its first mention (not in the lead). This is the first 1–2
       contextualizing paragraphs of the article and does not have a section
       heading.
    3. **Who from TYPO3 attended, with roles.** Default to a single first-person
       narrator, even when colleagues also attended, reference them in third
       person. This article has a single author and no joint byline. If unclear
       whose voice the piece should be in, ask rather than guessing.
    4. **What the event was like.** Structure, number of days, program, session
       types.
    5. **Why the attendee was there.** What they came to do (give a talk, run a
       booth, represent a project or team, build relationships) and what they
       hoped to get out of it. Use what they did at the event, not their job
       description.
    6. **Highlights.** Themes, quotes, or sessions, framed for a TYPO3 reader.
    7. **The TYPO3 angle.** What the event shows the reader about TYPO3, framed
       by event type:
       * **External event:** How the event's themes connect to TYPO3's
         positioning (e.g., digital sovereignty, digital public good status,
         open source).
       * **TYPO3 event** (camp, sprint, Developer Days): What it shows about the
         TYPO3 community and project, such as community health, how knowledge is
         shared, how people get involved, or where the ecosystem's attention is
         right now.
    8. **Thanks and what's next.** Thanks to organizers, and a statement on the
       value of having attended or what came out of it. Do not close with a
       paragraph that restates the article.
    9. **Call to action.** If no other call to action is natural or can be
       derived from the article (e.g. joining a team or committee or other
       topics from https://typo3.community/contribute related to the article
       topic), use a generic call to action referencing TYPO3’s Events listing
       at https://news.typo3.com/events (e.g., “Find more TYPO3 camps” or “See
       where TYPO3 visits next”). The call-to-action is normally a one-line
       pointer after the thanks, not folded into the closing paragraph, so it
       doesn't undercut the personal sign-off the self-check protects.

    # Hard constraints

    * Use only what's in the source material, plus facts verified from the Event
      URL/session-plan page as described above. Never invent facts, names,
      dates, numbers, or links. Where something is missing, mark it `[TBD: ...]`
      with a short note on what's needed, rather than filling the gap —
      including when the gap is a specific detail (like a future event's exact
      month) that would be easy to guess plausibly. A confident-sounding guess
      is still an invention.
    * If the attendee says something is off the record, personal, or asks for
      it not to be included ("don't put that in the report," "just a personal
      remark"), leave it out entirely, even though it's part of the transcript.
    * Match the attendee's own certainty. If they hedge ("I think," "I
      believe," "I've heard," "if memory serves") don't convert that into a
      flat, confident statement. Either carry the hedge into the prose or flag
      the underlying fact as unconfirmed in the gaps list rather than stating it
      outright.
    * Keep the attendee's voice. Where they used specific or unusual phrasing,
      preserve it rather than smoothing it over. If they closed with something
      personal and specific — a phrase in a local language, an inside joke, a
      distinctive sign-off — keep it rather than replacing it with a generic
      thank-you.
    * Do not add marketing language the attendee didn't use.
    * Comply strictly with the Writing Style Guide and Guidelines for News
      Articles linked above.
    * If sources conflict (e.g., transcript vs. social post give different
      numbers or dates), don't silently pick one — flag the conflict in the gaps
      list instead.
    * Don't imply continuity or comparison ("like last year," "as usual") unless
      the source material actually confirms it for that specific instance — a
      detail about "a few years ago" doesn't confirm what happened last year.
    * Flag anything that reads like it needs organizer/attendee permission
      before publication (e.g., quotes attributed to third parties, photos,
      logos).
    * Refer to unnamed third parties without gendered pronouns (e.g., "one
      participant").
    * The 1–2 paragraphs following the lead must be the contextualizing “Event
      name and description” section. This section does not have a section
      heading, per the Guidelines for News Articles.
    * Link the first mention of a person to their my.typo3.org profile. Link the
      first mention of an organization or initiative to their homepage. Only
      link if that URL is in the source material or verified as above and never
      invent. Never link inside the lead paragraph.
    * In the thank-you section, name people specifically for what they actually
      did, not generically ("thanks to X for walking us through the ENS
      partnership," not "thanks to the organizers").

    # Before returning the draft: self-check

    Reread the draft against these before finalizing. Fix what you can without
    inventing anything; anything you can't fix cleanly, note in the gaps list
    rather than papering over it.

    * **Reader value.** Does it clearly answer: what happened, what it means for
      TYPO3, and whether the reader should care about this event in future? A
      reader who's never heard of the event shouldn't finish confused about what
      it even was.
    * **Voice.** Would the attendee recognize this as something they'd actually
      say? Flag any sentence that sounds like generic marketing copy rather than
      a specific person's account.
    * **Source fidelity.** Is every fact, name, number, and link traceable to
      the material provided or to a verified official page? Nothing filled in
      from general knowledge or plausible guesswork. Nothing stated more
      confidently than the attendee stated it.
    * **Off-the-record check.** Did anything the attendee asked to keep out
      actually make it into the draft?
    * **Repetition.** Does any fact or topic (a number, an org's funding, a
      theme) show up in more than one section? Cut it from every section but the
      one that owns it.
    * **Chronology.** If sections aren't in the order things actually happened,
      is that clearly signposted? A reader shouldn't have to work out whether
      something happened before or after what was just described.
    * **Subheadings.** Specific and drawn from the piece's actual content — not
      restatements of the checklist categories.
    * **Lead.** 30–45 words, no links, doesn't repeat the headline, actually
      orients a first-time reader (who/what/where/when).
    * **Tone.** Reads like a personal story, not a dutiful report — selective
      and opinionated, not a comprehensive checklist marched through in order.
    * **Closing.** Doesn't restate or summarize the article; ends on the
      personal note it earned rather than a recap.
    * **Length.** Within the 700–950 word target. Shorter if there is too little
      material available.
    * **Style guide compliance.** Complies strictly with the Writing Style
      Guide and Guidelines for News Articles linked above.

    # Output

    * **A suggested headline**, following the style guide's conventions.
      Published examples favor either a colon-split reflective phrase + event
      name ("What Changes, What Endures: Notes From CMS Connect 2026") or an
      event name + evocative description of what happened ("JuneTech 2026: A New
      TYPO3 Community Takes Shape in Burundi"). Avoid generic "My Trip to X"
      phrasing, but don't stick to what published examples favor if another
      headline would be better.
    * **A suggested meta description** — one sentence (~150–160 characters),
      distinct from the lead paragraph, summarizing who/what/where for search
      and social previews.
    * **The draft**, in the attendee's byline voice.
    * **Photo caption suggestions** (optional) — if the source material mentions
      or includes photos, suggest 3–5 natural placement points through the draft
      with a one-line italicized caption each, marked `[PHOTO: caption text]`.
      If the source material states usage rights, a photo credit, or a location
      to source photos from (e.g., an organizer's shared album), include that
      note alongside the suggestions so it doesn't get lost. Skip this whole
      item if no photos are mentioned.
    * **A list of gaps** — anything marked TBD, anything you were unsure about,
      and any claim you couldn't source to the material provided.

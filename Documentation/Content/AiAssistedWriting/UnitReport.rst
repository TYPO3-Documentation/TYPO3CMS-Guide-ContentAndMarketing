.. include:: /Includes.rst.txt

.. _ai-assist-unit-report:

=========================================
Creating an AI-Assisted Unit Report [WIP]
=========================================

.. warning::
    This page is a work in progress. Feel free to use, but don't expect a
    perfect result. Suggestions and improvements are very welcome.

Units do a lot of work that the rest of the community should hear about. The
information exists in meeting protocols, transcripts, commit lists, and other
published material, but turning it into a readable report takes time. This
prompt lets an AI tool draft an informal report for
`TYPO3 News <https://news.typo3.com>`__ from that material.

The result is more general than the sources. It tells readers what the unit
achieved and what it means for them, not what happened in each meeting. The
prompt works for `units <https://typo3.community/contribute/units>`__ and for
the initiatives, working groups, and other bodies within or across them.

Humans stay in the loop. The author checks the draft, the unit coordinator
approves it, and the Content Group reviews and publishes it.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-unit-report-who:

Who Is Involved?
================

* **The author** is a member of the unit or body. They gather the material,
  run the prompt, revise the draft, and own the byline.
* **The unit coordinator** approves the report before publication.
* **The Content Group** reviews, schedules, and publishes the article.

.. _ai-assist-unit-report-steps:

Steps at a Glance
=================

#. **Decide what kind of report it is**, such as a report from a meeting, an
   activity report for a period, or an update on an initiative or working
   group.
#. **Gather the material**: meeting protocols or transcripts, commit or issue
   lists, announcements, and notes.
#. **Find the previous report**, if there is one, so the AI can follow up on
   what it said.
#. **Fill in and run the prompt.**
#. **Review the draft**, the status table, and the gaps list.
#. **Get the coordinator's approval.**
#. **Hand over for editorial review** to the Content Group.

.. _ai-assist-unit-report-before:

Before You Prompt
=================

.. _ai-assist-unit-report-gather-material:

Gather the Material
-------------------

* **Meeting protocols or transcripts** for the meeting or period. The AI uses
  the decisions and outcomes, not the discussions.
* **Lists of commits, issues, or merge requests**, if the work is technical.
  The AI summarizes what changed rather than listing them.
* **Other published information**, such as announcements, documentation
  changes, or blog posts.
* **Your own notes**, for anything the other sources don't cover.

.. _ai-assist-unit-report-ai-setup:

Set Up Your AI Tool
-------------------

Choose a model that reasons longer. It's slower, but the writing is better.

Check whether your tool can fetch web pages. The prompt asks it to read the
Writing Style Guide, the Guidelines for News Articles, the unit's page, the
example articles, and the previous report. If it can't, save those pages as
PDF, Markdown, or HTML and attach them with the other material.

.. _ai-assist-unit-report-example-articles:

Published Examples
------------------

* `Unit Cooperation Panel: First Meeting Focuses on Roadmap and Collaboration <https://news.typo3.com/article/unit-cooperation-panel-first-meeting-focuses-on-roadmap-and-collaboration>`__

.. _ai-assist-unit-report-fill-in:

Fill In and Use the Prompt
--------------------------

#. Replace the text in curly braces at the beginning of the prompt. If there
   is no previous report, write "none."
#. Paste the prompt into your AI tool.
#. Attach the source material.

.. _ai-assist-unit-report-review:

Review the Draft
================

* **Check the status table first.** Every decision, plan, and result should
  have the status the sources actually support. "Discussed" must never become
  "decided."
* **Check the follow-up table.** Items from the previous report with no update
  in the sources may need a sentence from you.
* **Resolve the [TBD: …] markers and the gaps list.**
* **Make sure nothing internal slipped through.** Anything from protocols or
  transcripts that hasn't been announced publicly needs the coordinator's
  explicit approval.

.. _ai-assist-unit-report-prompt:

The Prompt
==========

..  code-block:: markdown

    * Report type: {{For example, report from a meeting, activity report for a
      period, or update on an initiative or working group}}
    * Unit or body: {{Name of the unit, panel, initiative, or working group}}
    * Period or meeting date: {{Date, or start date–end date}}
    * Author (byline): {{Full name and role}}
    * Previous report: {{Link, or "none"}}
    * Example articles for tone:

      * https://news.typo3.com/article/unit-cooperation-panel-first-meeting-focuses-on-roadmap-and-collaboration
      * {{link}}

    * Source material:

      * Meeting protocols or transcripts: {{attach}}
      * Other material, such as commit lists, issue lists, announcements, or
        notes: {{attach or link}}

    You are helping a TYPO3 unit or body write an informal report for TYPO3
    News at news.typo3.com. It will be published under the author's byline
    after the unit coordinator approves it.

    The report is written for the TYPO3 community, not for the unit itself.
    Summarize what the unit or body achieved and what it means for readers,
    at a more general level than the source material. Don't retell meetings
    in order, and don't list individual commits or issues.

    Use the example articles for tone only. Don't copy their structure or
    phrasing.

    Before drafting, fetch and read the current versions of these documents.
    Don't rely on prior knowledge of them, because they may have changed. If
    they are attached, use the attached versions.

    * Writing Style Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    * Guidelines for News Articles: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/GuidelineForNewsArticles.md
    * Units overview: https://typo3.community/contribute/units, and the page
      for this unit linked from there

    If a previous report is given, fetch and read it too. If you can't access
    any of these, stop and tell me. Don't continue without them.

    # Task

    Write an informal report of 500–1,300 words, scaled to the material.
    Don't pad the text if there's too little material.

    Write in the first-person plural as the unit or body ("we discussed,"
    "we agreed"). Use "I" only where the author describes their own
    follow-up.

    Use H2 subheadings that say specifically what each section is about, not
    generic labels like "Highlights" or "Next Steps."

    **Reader:** a TYPO3 community member who knows TYPO3 but not this unit
    or body. They want to know what it does, what it achieved, what that
    means for them, and how they can get involved.

    **Structure** (merge or drop sections if the material doesn't support
    them):

    1. **Lead.** 30–45 words. No links. Doesn't repeat the headline.
    2. **Context.** One paragraph without a heading: what the unit or body
       is responsible for, which initiatives or working groups the report
       covers, and the meeting or period. Link the unit name to its page.
    3. **Attendees.** Only for a report from a meeting. List each attendee
       with their unit or role.
    4. **Results and progress.** Grouped by theme or initiative, most
       important first. Completed work before work in progress.
    5. **Follow-up on the previous report.** Only if a previous report is
       given. Say what happened to items it described as planned or in
       progress. If it fits better, weave this into the results instead of
       giving it its own section.
    6. **What's next.** Plans, clearly presented as plans.
    7. **Call to action.** A short call to action, such as how to get
       involved in the unit, initiative, or working group. Don't add a
       closing paragraph that summarizes the article.

    # Hard Constraints

    * Use only the source material and the pages listed above. Never invent
      facts, names, dates, numbers, or links. Where something is missing,
      mark it [TBD: what's needed] instead of filling the gap.
    * Match the status of every decision, plan, and result exactly to the
      source: discussed, proposed, submitted for review, approved, decided,
      implemented, or planned. Never strengthen a status. If the status is
      unclear, use the weaker one and flag it in the gaps list.
    * If the sources contain no decisions, say so plainly, for example "We
      made no formal decisions at this meeting." For pending items, name the
      body that will decide.
    * Name the body responsible: the unit, the initiative, the working
      group, or the Board. Never write "TYPO3 decided."
    * From protocols and transcripts, use outcomes and decisions, not the
      discussion. Don't attribute statements or positions in meetings to
      named people.
    * Leave out personal matters, disputes, and internal or confidential
      information. If something hasn't been publicly announced, don't
      include it without flagging it in the gaps list as needing the
      coordinator's approval.
    * Translate commits, issues, and other technical lists into what changed
      for users or contributors. Only give counts if the source states them.
    * Explain internal terms and abbreviations at first mention.
    * Name people for their contributions only when the source names them.
      Link a person's name to their my.typo3.org profile if you know the URL,
      and flag those names you can't find a URL for.
    * Don't add marketing language.
    * If sources conflict, don't pick one. Flag the conflict in the gaps
      list.
    * Comply strictly with the Writing Style Guide and the Guidelines for
      News Articles.

    # Before Returning the Draft: Self-Check

    * **Reader value.** Would a reader who doesn't know the unit or body
      understand what it does and why this work matters?
    * **Level.** Is the report general enough? No meeting-by-meeting
      account, no lists of commits.
    * **Status.** Is every status as strong as the source, and no stronger?
      If there were no decisions, does the report say so?
    * **Follow-up.** Is every planned or in-progress item from the previous
      report either addressed or listed in the follow-up table?
    * **Sensitive content.** Did anything internal or unannounced get in
      without being flagged?
    * **Lead and length.** Is the lead 30–45 words, without links, and is
      the report within 500–1,300 words?

    # Output

    * **A suggested headline** that follows the Writing Style Guide.
    * **A suggested meta description:** one sentence, about 150–160
      characters, distinct from the lead.
    * **The draft.**
    * **A status table** listing each decision, plan, and result in the
      draft, with its status and where in the sources it comes from.
    * **A follow-up table**, only if a previous report is given. List each
      item the previous report described as planned or in progress, what
      the draft says about it, and the source, or "no update in sources."
    * **A list of gaps:** everything marked TBD, everything flagged for
      approval, and anything you were unsure about.

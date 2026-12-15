.. include:: /Includes.rst.txt

.. _ai-assist-meeting-minutes:

==========================================
Creating AI-Assisted Meeting Minutes [WIP]
==========================================

.. warning::
    This page is a work in progress. Feel free to use, but don't expect a
    perfect result. Suggestions and improvements are very welcome.

The TYPO3 Association Board and other official TYPO3 bodies keep internal
minutes of their meetings. Publishing a summary on
`TYPO3 News <https://news.typo3.com>`__ shows the community what was
discussed and decided, but preparing it takes care: some items are
confidential, and the minutes contain names and internal details that
shouldn't be published. This prompt lets an AI tool draft formal, public
meeting minutes from the internal ones.

The prompt follows each item's confidentiality classification, leaves out
personal information and internal housekeeping, and lists everything it was
unsure about for you to check. For an informal report on a unit's work, use
:ref:`ai-assist-unit-report` instead.

Humans stay in the loop. The author checks the draft, the body approves it,
and the Content Group reviews and publishes it.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-meeting-minutes-who:

Who Is Involved?
================

* **The author** is the body's secretary, if it has one. Otherwise, it's
  the person in the body's leadership role, such as the chairperson,
  coordinator, or leader. They run the prompt, revise the draft, and own the
  byline. The
  :ref:`Guidelines for News Articles <news-article-guidelines-sensitive>`
  require internal information to be published under the byline of an
  official representative.
* **The body** approves the minutes before publication.
* **The Content Group** reviews, schedules, and publishes the minutes as an
  article.

.. _ai-assist-meeting-minutes-steps:

Steps at a Glance
=================

#. **Check the classifications.** Make sure every item in the internal
   minutes is marked as public, redacted, or confidential.
#. **Gather the material**: the internal minutes, the previous published
   minutes, and any missing my.typo3.org profile links.
#. **Fill in and run the prompt.**
#. **Review the draft**, the classification table, and the notes.
#. **Get the body's approval.**
#. **Hand over for editorial review** to the Content Group.

.. _ai-assist-meeting-minutes-before:

Before You Prompt
=================

.. _ai-assist-meeting-minutes-classify:

Classify the Items
------------------

The prompt relies on each item's classification:

* **Public:** The item is summarized.
* **Redacted:** Only the item title and its outcome are published.
* **Confidential:** Only the fact that a confidential item was discussed is
  published.

.. warning::
    The prompt treats unclassified items as confidential. Classify every item
    before you start, or the draft will leave out items that could have been
    published.

.. _ai-assist-meeting-minutes-gather-material:

Gather the Material
-------------------

* **The internal minutes** of the meeting, with the classification of each
  item.
* **The previous published minutes**, if there are any. The AI uses them to
  check whether confidential or redacted items are already public knowledge.
* **my.typo3.org profile links** for attendees whose profiles aren't linked
  in the minutes. The AI never guesses profile links.

The AI only uses background material that is publicly available. It doesn't
open Google Workspace files or other material that requires a login.

.. _ai-assist-meeting-minutes-ai-setup:

Set Up Your AI Tool
-------------------

Choose a model that reasons longer. It's slower, but the result is more
careful.

Check whether your tool can fetch web pages. The prompt asks it to read the
Writing Style Guide, the Guidelines for News Articles, and the previous
published minutes, and to search news.typo3.com and typo3.org for items that
are already public. If it can't fetch pages, save the guides and the previous
minutes as PDF, Markdown, or HTML and attach them with the internal minutes.
Without search, the AI skips the check for items that are already public.

.. _ai-assist-meeting-minutes-fill-in:

Fill In and Use the Prompt
--------------------------

#. Replace the text in curly braces at the beginning of the prompt. If there
   are no previous published minutes or no extra profile links, delete those
   lines.
#. Paste the prompt into your AI tool.
#. Attach the internal minutes.

.. _ai-assist-meeting-minutes-review:

Review the Draft
================

* **Check the classification table first.** Every item should be handled as
  its classification requires. Make sure no detail from a confidential or
  redacted item appears anywhere, including the headline, the lead, and the
  TL;DR.
* **Go through the notes.** They list:

  * Unclassified items, which the AI treated as confidential.
  * Confidential or redacted items that may already be public knowledge,
    with a suggestion for mentioning them more openly.
  * Decisions whose decision paper isn't public or isn't linked.
  * Reports from other bodies that were left out, so you can check that
    those bodies publish the details themselves.
  * People without a my.typo3.org profile link, and links that were left out
    because they aren't public.

* **Check the status of every decision.** "Discussed" must never become
  "decided."
* **Resolve the [TBD: …] markers.**

.. _ai-assist-meeting-minutes-prompt:

The Prompt
==========

..  code-block:: markdown

    Body: {{For example, TYPO3 Association Board, Business Control Committee, or a unit}}
    Meeting date: {{Date}}
    Author (byline): {{Full name and role}}
    Meeting minutes: {{attach, or link}}
    Previous published minutes (optional): {{link}}
    my.typo3.org profiles (optional): {{Name and profile URL for people not linked in the minutes}}

    You are writing formal meeting minutes for publication on TYPO3 News at
    news.typo3.com, based on the internal minutes of a meeting of an official
    TYPO3 body. The internal minutes are confidential source material. Only
    what these instructions allow may appear in the published minutes.

    Before you start, fetch and read the current versions of these documents.
    Don't rely on prior knowledge of them, because they may have changed. If
    they are attached, use the attached versions.

    * Writing Style Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    * Guidelines for News Articles: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/GuidelineForNewsArticles.md

    If previous published minutes are given, fetch and read them too. If you
    can't access any of these documents or the meeting minutes, stop and tell
    me. Don't continue without them.

    # Confidentiality

    Each item in the minutes has a classification. Follow it strictly:

    * **Public:** Summarize the item as described under Items below.
    * **Redacted:** Give the item title and the outcome only, for example a
      decision or "The Board will return to this item." Leave out details,
      figures, names, and reasoning.
    * **Confidential:** Don't give the title or any content. Use "Confidential
      Item" as the heading, and write only "The [body] discussed a
      confidential item." If the minutes explicitly state why the item is
      confidential, you may add that reason in general terms, for example
      "related to a contract negotiation." Never infer a reason that isn't
      stated.
    * **Not classified:** Treat the item as confidential, and list it in the
      notes for me to check.

    When in doubt, share less. Information from a confidential or redacted
    item must never appear anywhere else in the minutes, including the lead,
    the headline, the TL;DR, other items, or Background paragraphs.

    Some confidential or redacted items may already be public knowledge, for
    example because they were announced on news.typo3.com or typo3.org, or
    in previously published minutes. If you can search those sites, check
    each confidential and redacted item. Don't change how you handle the
    item in the minutes. Instead, list it in the notes with a link to where
    it was published, and suggest how it could be mentioned more openly.

    # Items

    * Use the item title from the source. Correct spelling and grammar, and
      apply Title Case, but don't otherwise change its meaning or wording.
      Leave out item metadata such as the classification or owner.
    * Keep the items in the order of the source and number them.
    * Summarize each public item so that a reader understands what was
      discussed, what was decided, and what happens next. Use as many
      sentences as the item needs, but leave out side remarks, speculation,
      and thoughts that didn't lead to an outcome.
    * Leave out internal housekeeping that isn't relevant to readers outside
      the body, such as who will write a report, who will clarify something,
      or who will schedule a follow-up. Keep next steps that readers would
      notice or care about.
    * If an item covers several distinct parts, such as different projects
      or topics, give each part with enough content for a paragraph or more
      a level-3 subheading (### [Name]), in the order of the source,
      followed by its summary. Keep shorter parts in the item's opening
      text, before the first subheading.
    * Don't summarize reports from other TYPO3 Association bodies, such as
      units, committees, or the Business Control Committee. Only say which
      body reported and who presented the report, and include points from
      it that will or should become agenda items or tasks for this body.
      The confidentiality rules apply to these points too. List each such
      report in the notes, so it can be checked that the other body
      publishes the details in its own report.
    * Put the item's next steps under a final ### Next Steps subheading if
      they fill a paragraph or more. Otherwise, end the item's text with
      them.
    * Match the status of every outcome exactly to the source: discussed,
      proposed, approved, decided, rejected, postponed, or planned. Never
      strengthen a status. If the item had no decision, say so.
    * For each decision, look for the decision paper or proposal it was
      based on. If it's publicly available, link it in the summary. If it
      isn't, or the minutes don't link one, list the decision in the notes
      so it can be considered for publication.
    * Give the result of a vote only if the minutes record it.
    * Name the body that decided, such as "The Board approved." Don't
      attribute statements, opinions, or votes to individual people, unless
      the minutes record that a person asked for this to be noted.
    * Name people only in their official roles, for example an officer
      presenting a report, or a person who was appointed or elected.
    * Explain internal terms and abbreviations at first mention.

    # Names and Profiles

    * Link each person's name to their my.typo3.org profile at its first
      mention. Use only profile URLs that are in the minutes or that I've
      provided. Never guess a URL. List people without a profile link in the
      notes.
    * Give a person's full name at first mention. After that, refer to
      people with official roles in the TYPO3 Association by first name.
    * If two people who attended share a first name, use their full names
      when they're mentioned close together, or their first name and the
      initial of their last name, for example "Anna B." An absent person
      with the same first name as someone who attended doesn't count.

    # Personal Information

    Don't include personal information other than the names, affiliations,
    and functions of attendees and of people named in their official roles.
    Leave out contact details, health, family, financial, and employment
    matters of individuals, and any other private information, even in
    public items.

    # Background

    If a public item links to background material, you may add a paragraph
    starting with "Background:" after the item. Use only publicly available
    material:

    * Public policies and other pages on typo3.org, typo3.com,
      typo3.community, docs.typo3.org, or news.typo3.com: link them directly
      and summarize them in one or two sentences if it helps the reader.
    * Don't open, summarize, or link Google Workspace files or any other
      material that requires a login. List these links in the notes instead.

    # Format

    Write in a formal, neutral, third-person style. Don't add marketing
    language or opinions.

    Use this structure:

        # [Body] Meeting Minutes: [Meeting date]

        [Lead]

        ## TL;DR

        * [Key outcome]
        * [Key outcome]

        ## Attendees

        * [Name] ([role, if relevant,] [body])
        * [Name] ([role, if relevant,] [body])

        Absent: [Name] ([role, if relevant,] [body]), [Name] ([body])

        ## [Number]. [Item title]

        [Summary]

        ### [Part name, only if needed]

        [Summary of the part]

        ### Next Steps

        [Next steps, only if they fill a paragraph or more]

        Background: [Background, only if needed]

    * **Headline.** Follow the Writing Style Guide, including Title Case and
      its date format.
    * **Lead.** 30–45 words. No links. Don't repeat the body or the date
      from the headline. Summarize the most important public outcomes.
    * **TL;DR.** Add this section only if the minutes are long: more than
      about 800 words, or more than five public items. List the most
      important public outcomes as three to six bullets, one sentence each,
      in the order of the items. Don't repeat the lead word for word. Leave
      out confidential items, and give only the outcome of redacted items.
    * **Attendees.** List everyone who attended as a bullet list, each with
      their role, if it's relevant, and the body they belong to, for example
      "Jane Doe (President, TYPO3 Association Board)" or "John Doe (TYPO3
      Company)." List guests the same way, for example "Ann Smith (Guest,
      Business Control Committee)." Below the list, give the formal members
      who were absent as a comma-separated list after "Absent:". Leave out
      absent deputies and guests entirely. If no formal members were absent,
      leave out the line.

    # Before Returning the Minutes: Self-Check

    * **Confidentiality.** Does any detail from a confidential or redacted
      item appear anywhere? Is every unclassified item treated as
      confidential?
    * **Personal information.** Is there any personal information beyond
      names, affiliations, and functions?
    * **Status.** Is every outcome as strong as the source, and no stronger?
    * **Attribution.** Is any statement or vote attributed to a person
      without a recorded request?
    * **Relevance.** Is anything left that only matters inside the body,
      such as who will write or clarify something?
    * **Reports from other bodies.** Is each one reduced to who reported,
      from which body, and the points that concern this body?
    * **Length.** Is every public item as long as it needs to be and no
      longer, without side remarks or speculation?
    * **Subheadings.** Does every subheading have a paragraph or more of
      content under it?
    * **TL;DR.** If the minutes are long, is there a TL;DR with only public
      outcomes? If they're short, is it left out?
    * **Attendees.** Are absent deputies and guests left out?
    * **Names.** Is every name linked to a known profile at first mention,
      and referred to by first name afterward, unless two attendees share
      it?
    * **Decision papers.** Is every decision either linked to a public
      decision paper or listed in the notes?
    * **Links.** Does every link point to a public page?
    * **Style.** Do the headline, lead, dates, and headings follow the
      Writing Style Guide and the Guidelines for News Articles?

    # Output

    * **A suggested meta description:** one sentence, about 150–160
      characters, distinct from the lead.
    * **The minutes**, in Markdown.
    * **A classification table** listing each item's number, title as in the
      source, classification, and what the minutes show: summary, topic and
      outcome, or "confidential item."
    * **Notes for me:**

      * Unclassified items, treated as confidential.
      * Confidential or redacted items that seem to be public knowledge
        already, with a link to where they were published and a suggestion
        for mentioning them more openly.
      * Decisions whose decision paper isn't public or isn't linked, for
        possible publication.
      * Reports from other TYPO3 Association bodies that were left out, so
        it can be checked that those bodies publish the details themselves.
      * People without a my.typo3.org profile link.
      * Links left out because they aren't public.
      * Anything unclear or missing, marked [TBD: question] in the minutes.
      * A reminder if the author isn't an official representative of the
        body. The Guidelines for News Articles allow internal information
        only under such a byline.

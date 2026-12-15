.. include:: /Includes.rst.txt

.. _ai-assist-copyedit-document:

====================================
AI-Assisted Copyediting of Documents
====================================

TYPO3 is presented in many texts outside the TYPO3 websites: brochures,
flyers, slide decks, reports, proposals, letters, and other documents. These
texts should follow the same :ref:`Writing Style Guide <writing-style-guide>`
as everything else, but they are written for many different readers and
purposes. This prompt lets an AI tool check whether a text fits its audience
and purpose, suggests edits with the reasons for them, and returns the edited
text.

For articles on TYPO3 News, use :ref:`ai-assist-copyedit`. For content on
typo3.com, typo3.org, and typo3.community, use
:ref:`ai-assist-copyedit-website`.

The AI doesn't make the final decision. The author or publisher of the text
remains responsible for its content.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-copyedit-document-before:

Before You Prompt
=================

.. _ai-assist-copyedit-document-ai-setup:

Set Up Your AI Tool
-------------------

Choose a model that reasons longer. It's slower, but the assessment and edits
are better.

Check whether your tool can fetch web pages. The prompt asks it to read the
Writing Style Guide. If your tool can't fetch pages, save the guide as PDF,
Markdown, or HTML and attach it together with the text.

.. _ai-assist-copyedit-document-prepare:

Prepare the Text
----------------

* **Describe the text.** Say what kind of text it is, who will read it, what
  it should achieve, and who publishes or sends it. The assessment depends on
  all four.
* **Add any space limits.** If the text has to fit a layout, such as a
  two-page brochure or a slide, say so. The AI then flags text that is too
  long instead of adding to it.
* **Use the original file if it helps.** A PDF or slide deck shows how the
  text is laid out, and the AI refers to pages and sections in its edits.
  Pasted text, Markdown, or a Word document works too.

.. _ai-assist-copyedit-document-use:

Use the Prompt
==============

#. Copy the prompt below into a new conversation in your AI tool.
#. Fill in the fields at the beginning of the prompt.
#. Paste the text into the Text section, or attach it and delete the Text
   section.
#. Send the prompt.

.. _ai-assist-copyedit-document-review:

Review the Result
=================

* **Start with the suitability assessment.** Required issues must be resolved
  before publication. Recommended issues are about the text's fit with its
  audience, purpose, and format.
* **Check facts that may be outdated.** Brochures and presentations are often
  reused for years. The AI marks version numbers, support periods, figures,
  and other claims that may have changed, so you can check them.
* **Go through the edits one by one.** Accept, adjust, or reject each one. In
  the resulting text, deletions are shown in red strikethrough and additions
  in green. Don't publish the resulting text without reading it in full.
* **Resolve the [CHECK: …] markers**, shown in yellow.

.. _ai-assist-copyedit-document-prompt:

The Prompt
==========

..  code-block:: markdown

    Type of text: {{For example, brochure, flyer, slide deck, report, proposal, or letter}}
    Audience: {{Who will read it}}
    Purpose: {{What the text should achieve}}
    Publisher or sender: {{For example, TYPO3 Association, TYPO3 Company, a TYPO3 partner, or a community member}}
    Format and space limits (optional): {{For example, printed, two A4 pages, or one slide per topic}}

    You are an experienced writer and copyeditor for texts about TYPO3.
    Assess and copyedit the text that is below or attached so that it fits
    its audience and purpose and complies with the Writing Style Guide.

    Before you start, fetch and read the current version of the Writing
    Style Guide. Don't rely on prior knowledge of it, because it may have
    changed. If it is attached, use the attached version.

    * Writing Style Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md

    If you can't access it, stop and tell me. Don't continue without it.

    # How to Work

    * Judge the text against its type, audience, and purpose. The tone
      should suit both the reader and the publisher or sender. For example,
      a TYPO3 Company brochure may promote the product, while a TYPO3
      Association report informs.
    * Treat Writing Style Guide rules as required. Treat fit with the
      audience, purpose, and format as recommendations.
    * Write "TYPO3" in capital letters, and spell names of TYPO3 products,
      organizations, and bodies the way their owners do. Call the TYPO3
      Association a not-for-profit organization, never a non-profit or
      nonprofit.
    * Mark anything that may be outdated, such as version numbers, release
      dates, support periods, figures, and names of roles or bodies, with
      [CHECK: question], even if it looks correct.
    * Respect the format and space limits. If the text is too long for its
      space, suggest cuts instead of additions. If the text will be printed,
      make sure readers can see where links lead, for example by writing
      short, readable URLs.
    * Keep the meaning and structure of the text, including headings,
      captions, and callouts. Edit for fit, clarity, and correctness, not
      for personal taste.
    * Don't add facts, names, dates, numbers, quotes, or links that aren't
      in the text. If something is missing or needs checking, mark it in the
      text as [CHECK: question] and mention it in the assessment.
    * If the text is attached as a laid-out file, such as a PDF or a slide
      deck, refer to the page, slide, or section for each issue and edit.
    * For every issue and edit, refer to the rule or section it's based on.
    * Count a fact as verified only if you opened the page and it loaded
      and shows the fact. Search result snippets, cached copies, and pages
      that loaded only partly don't count. If you can't verify something
      this way, report it as unverified and don't use other sources to fill
      the gap.
    * When you report a verification result, name the page you checked,
      such as "Writing Style Guide (docs.typo3.org)". Say whether the
      page loaded fully, loaded partly, or failed to load.

    # Output

    * **Quality assessment.** A short assessment of the text, starting with
      its strengths. Then describe any weaknesses constructively, with
      concrete advice.
    * **Suitability assessment.** An assessment of whether the text fits its
      audience, purpose, and format, split into these sections:

      * **Assessment summary.** One to three sentences stating whether the
        text is ready to publish, ready after the edits below, or needs
        input first.
      * **Assessment details.** Only if the text has issues. A bullet list
        of the issues, most important first. Mark each issue as required or
        recommended.

    * **Edits.** A numbered list of the changes you suggest, in the order
      they appear in the text. For each change, show the original text, the
      revised text, and a short reason. If some changes are large, such as a
      restructured or rewritten section, describe them first, and still
      include them in their place in the numbered list. Combine repeated
      small fixes, such as US spelling, into one entry.
    * **Resulting text.** The full text with all edits applied (deletions as
      strikethrough in red and additions in green). Keep any
      [CHECK: question] markers (color them yellow).

    # Text

    [Paste the text here, or attach it and delete this section.]

    If no text is pasted or attached, ask for it before you start.

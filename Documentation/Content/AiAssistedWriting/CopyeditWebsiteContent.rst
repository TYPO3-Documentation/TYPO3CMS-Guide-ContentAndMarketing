.. include:: /Includes.rst.txt

.. _ai-assist-copyedit-website:

==========================================
AI-Assisted Copyediting of Website Content
==========================================

Each of the TYPO3 project's websites has its own purpose, audience, and tone,
as described in :ref:`What Content Goes Where <what-goes-where>`. Content
that fits one website well can be out of place on another. This prompt lets
an AI tool check whether content fits the website it's for, suggests edits
with the reasons for them, and returns the edited text. It also checks the
content against the :ref:`Writing Style Guide <writing-style-guide>`.

The prompt is for content on typo3.com, typo3.org, and typo3.community. For
articles on TYPO3 News, use :ref:`ai-assist-copyedit` instead. For brochures,
flyers, slide decks, reports, proposals, letters, and other documents, use
:ref:`ai-assist-copyedit-document`.

The AI doesn't make the final decision. The editors responsible for the
website decide what is published, and they remain responsible for the
content.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-copyedit-website-before:

Before You Prompt
=================

.. _ai-assist-copyedit-website-ai-setup:

Set Up Your AI Tool
-------------------

Choose a model that reasons longer. It's slower, but the assessment and edits
are better.

Check whether your tool can fetch web pages. The prompt asks it to read the
Writing Style Guide, What Content Goes Where, and, if you give one, the page
the content is for. If your tool can't fetch pages, save them as PDF,
Markdown, or HTML and attach them together with the content.

.. _ai-assist-copyedit-website-prepare:

Prepare the Content
-------------------

* **Say which website the content is for**, and the URL of the page or where
  on the website the content will go.
* **Describe the purpose of the page**, if you can. Knowing what the page
  should help visitors do makes the assessment more precise.
* **Include the headings, links, and calls to action.** The prompt checks
  these too.
* **Use a text-based format.** Pasted text, Markdown, or a Word document works
  best.

.. _ai-assist-copyedit-website-use:

Use the Prompt
==============

#. Copy the prompt below into a new conversation in your AI tool.
#. Fill in the fields at the beginning of the prompt.
#. Paste the content into the Content section, or attach it and delete the
   Content section.
#. Send the prompt.

.. _ai-assist-copyedit-website-review:

Review the Result
=================

* **Start with the suitability assessment.** Required issues must be resolved
  before publication. Recommended issues are about the content's fit with the
  website's purpose, audience, and placement.
* **Consider moving content.** If the AI suggests that some content belongs
  on another website, discuss it with the editors of that website. Time-bound
  content, such as announcements, usually belongs on TYPO3 News.
* **Go through the edits one by one.** Accept, adjust, or reject each one. In
  the resulting text, deletions are shown in red strikethrough and additions
  in green. Don't publish the resulting text without reading it in full.
* **Resolve the [CHECK: …] markers**, shown in yellow.

.. _ai-assist-copyedit-website-prompt:

The Prompt
==========

..  code-block:: markdown

    Website: {{typo3.com, typo3.org, or typo3.community}}
    Page URL or intended location: {{URL, or where on the website the content will go}}
    Purpose of the page (optional): {{What the page should help visitors do}}

    You are an experienced web writer and copyeditor for the TYPO3 project's
    websites. Assess and copyedit the website content that is below or
    attached so that it fits the website it's for and complies with the
    Writing Style Guide.

    Before you start, fetch and read the current versions of these two
    documents. Don't rely on prior knowledge of them, because they may have
    changed. If they are attached, use the attached versions.

    * Writing Style Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    * What Content Goes Where: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WhatGoesWhere.md

    If a page URL is given, fetch the page too, so you can see the content in
    context. If you can't access any of these, stop and tell me. Don't
    continue without them.

    # How to Work

    * Judge the content against its website's core question, audience,
      funnel position, topics, and calls to action, as described in What
      Content Goes Where. Each website has its own purpose and tone:
      typo3.com may promote the product, while typo3.org and typo3.community
      inform and invite participation.
    * Website content is evergreen. Flag anything time-bound, such as
      "recently," "this year," "new," or announcements, and suggest moving
      it to news.typo3.com.
    * If some or all of the content belongs on another website, say which
      one and why.
    * Treat Writing Style Guide rules as required. Treat fit with the
      website's purpose, audience, and placement as recommendations.
    * Write for the web. Visitors scan, so use descriptive headings, short
      paragraphs, and descriptive link text.
    * Keep the meaning and structure of the content. Edit for fit, clarity,
      and correctness, not for personal taste.
    * Don't add facts, names, dates, numbers, quotes, or links that aren't
      in the content. If something is missing or needs checking, mark it in
      the text as [CHECK: question] and mention it in the assessment.
    * For every issue and edit, refer to the rule or section it's based on.
    * Count a fact as verified only if you opened the page and it loaded
      and shows the fact. Search result snippets, cached copies, and pages
      that loaded only partly don't count. If you can't verify something
      this way, report it as unverified and don't use other sources to fill
      the gap.
    * When you report a verification result, name the page you checked,
      such as "What Content Goes Where (docs.typo3.org)". Say whether the
      page loaded fully, loaded partly, or failed to load.

    # Output

    * **Quality assessment.** A short assessment of the content, starting
      with its strengths. Then describe any weaknesses constructively, with
      concrete advice.
    * **Suitability assessment.** An assessment of whether the content fits the
      website it's for, split into these sections:

      * **Assessment summary.** One to three sentences stating whether the
        content is ready to publish, ready after the edits below, needs
        input first, or belongs on another website.
      * **Assessment details.** Only if the content has issues. A bullet
        list of the issues, most important first. Mark each issue as
        required or recommended. For placement issues, name the website the
        content belongs on.

    * **Edits.** A numbered list of the changes you suggest, in the order
      they appear in the content. For each change, show the original text,
      the revised text, and a short reason. If some changes are large, such
      as a restructured or rewritten section, describe them first, and
      still include them in their place in the numbered list. Combine
      repeated small fixes, such as US spelling, into one entry.
    * **Page title and meta description.** Suggest a page title and a meta
      description of about 150–160 characters, if the content doesn't have
      them or they can be improved.
    * **Resulting text.** The full content with all edits applied (deletions
      as strikethrough in red and additions in green). Keep any
      [CHECK: question] markers (color them yellow).

    # Content

    [Paste the content here, or attach it and delete this section.]

    If no content is pasted or attached, ask for it before you start.

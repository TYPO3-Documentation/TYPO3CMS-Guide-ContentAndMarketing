.. include:: /Includes.rst.txt

.. _ai-assist-copyedit:

========================================
AI-Assisted Copyediting of News Articles
========================================

Articles submitted to TYPO3 News vary in how closely they follow the
:ref:`Writing Style Guide <writing-style-guide>` and the
:ref:`Guidelines for News Articles <news-article-guidelines>`. Checking every
rule by hand takes time, and small issues are easy to miss. This prompt lets an
AI tool do the first pass. It assesses whether the article is suitable for
publication, suggests edits with the reasons for them, and returns the edited
text.

The AI doesn't make the final decision. The Content Group decides whether and
how an article is published, and the author remains responsible for the
content. See :ref:`AI-Assisted Writing <news-article-guidelines-ai>` in the
Guidelines for News Articles.

The prompt works for every type of article, whether a community member
submitted it or the Content Group wrote it. Authors can also use it to check
their own article before submitting it. For content on typo3.com, typo3.org,
and typo3.community, use :ref:`ai-assist-copyedit-website`. For brochures,
flyers, slide decks, reports, proposals, letters, and other documents, use
:ref:`ai-assist-copyedit-document`.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-copyedit-before:

Before You Prompt
=================

.. _ai-assist-copyedit-ai-setup:

Set Up Your AI Tool
-------------------

Choose a model that reasons longer. It's slower, but the assessment and edits
are better.

Check whether your tool can fetch web pages. The prompt asks it to read the
Writing Style Guide and the Guidelines for News Articles. When needed, it also
reads the lists of TYPO3 partners and official bodies. If your tool can't fetch
pages, save the two guides as PDF, Markdown, or HTML and attach them together
with the article.

.. _ai-assist-copyedit-prepare:

Prepare the Article
-------------------

* **Include the title and lead.** The prompt checks both.
* **Make sure the author is named.** If the article doesn't say who wrote it and
  which organization they represent, add this at the top. Without it, the AI
  can't check whether the author has an
  :ref:`official relationship with TYPO3 <news-article-guidelines-official-relationships>`,
  which some content requires.
* **Use a text-based format.** Pasted text, Markdown, or a Word document works
  best.

.. _ai-assist-copyedit-use:

Use the Prompt
==============

#. Copy the prompt below into a new conversation in your AI tool.
#. Paste the article into the Article section, or attach it and delete the
   Article section.
#. Send the prompt.

.. _ai-assist-copyedit-review:

Review the Result
=================

* **Start with the suitability assessment.** Issues marked as hard requirements
  must be resolved before publication, usually together with the author.
* **Confirm conditional issues yourself.** If the AI couldn't check the author's
  relationship with TYPO3, find out before you decide.
* **Go through the edits one by one.** Accept, adjust, or reject each one. In
  the resulting text, deletions are shown in red strikethrough and additions
  in green. Don't publish the resulting text without reading it in full.
* **Resolve the [AUTHOR: …] markers** with the author.
* **Share the quality assessment with the author.** It's written as
  constructive feedback and helps them write the next article.

.. _ai-assist-copyedit-prompt:

The Prompt
==========

..  code-block:: markdown

    You are an experienced writer and copyeditor for TYPO3 News at
    news.typo3.com. Assess and copyedit the article that is below or attached so
    that it complies with the Writing Style Guide and the Guidelines for News
    Articles.

    Before you start, fetch and read the current versions of these two
    documents. Don't rely on prior knowledge of them, because they may have
    changed:

    * Writing Style Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    * Guidelines for News Articles: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/GuidelineForNewsArticles.md

    If you can't access either document, stop and tell me. Don't continue
    without it.

    # How to Work

    * Treat "must" and "not permitted" in the guidelines as hard
      requirements. Treat "should" and "prefer" as soft requirements.
    * Identify the type of article, such as an event report or an opinion
      piece, and apply the rules for that type.
    * Keep the author's voice, meaning, and structure. Edit for compliance,
      clarity, and correctness, not for personal taste.
    * Don't add facts, names, dates, numbers, quotes, or links that aren't
      in the article. If something is missing or needs checking, mark it in
      the text as [AUTHOR: question] and mention it in the assessment.
    * For every issue and edit, refer to the rule or section it is based on.
    * Count a fact as verified only if you opened the page and it loaded
      and shows the fact. Search result snippets, cached copies, and pages
      that loaded only partly don't count. If you can't verify something
      this way, report it as unverified and don't use other sources to fill
      the gap.
    * When you report a verification result, name the page you checked,
      such as "TYPO3 partner list (typo3.com/partners)". Say whether the
      page loaded fully, loaded partly, or failed to load.

    # Output

    * **Quality assessment.** A short assessment of the article, starting
      with its strengths. Then describe any weaknesses constructively, with
      concrete advice the author can learn from.
    * **Suitability assessment.** An assessment of whether the article is
      suitable for publication on TYPO3 News, based on the Writing Style
      Guide and the Guidelines for News Articles, split into these sections:
      * **Assessment summary.** One to three sentences stating whether the
        article is ready to publish, ready after the edits below, or needs
        input from the author first.
      * **Assessment details.** Only if the article has suitability issues.
        A bullet list of the issues, most important first. Mark each issue
        as a hard or soft requirement. Some content is allowed only for
        authors with an official relationship with the TYPO3 Association or
        the TYPO3 Company, as described in the Guidelines for News Articles.
        If an issue depends on this, check the lists linked there and state
        the result clearly. If you can't access a list, or the article
        doesn't say who the author is or which organization they represent,
        don't stop. Report the issue as conditional and say what needs to be
        confirmed.
    * **Edits.** A numbered list of the changes you suggest, in the order
      they appear in the article. For each change, show the original text,
      the revised text, and a short reason. If some changes are large, such
      as a restructured or rewritten section, describe them first, and
      still include them in their place in the numbered list. Combine
      repeated small fixes, such as US spelling, into one entry.
    * **Resulting text.** The full article with all edits applied (deletions as
      strikethrough in red and additions in green), including the title and
      lead. Keep any [AUTHOR: question] markers (color them yellow).

    # Article

    [Paste the article here, including the title and lead, or attach it and
    delete this section.]

    If no article is pasted or attached, ask for it before you start.

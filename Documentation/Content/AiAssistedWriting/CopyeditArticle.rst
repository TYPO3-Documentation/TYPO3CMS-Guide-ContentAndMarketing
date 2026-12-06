.. include:: /Includes.rst.txt

.. _ai-assist-copyedit:

===============================
Copyedit Article for TYPO3 News
===============================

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
    * **Resulting text.** The full article in Markdown with all edits
      applied, including the title and lead. Keep any [AUTHOR: question]
      markers.

    # Article

    [Paste the article here, including the title and lead, or attach it and
    delete this section.]

    If no article is pasted or attached, ask for it before you start.

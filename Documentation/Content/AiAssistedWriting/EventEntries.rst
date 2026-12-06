.. include:: /Includes.rst.txt

.. _ai-assist-event-entries:

=============================================
Creating AI-Assisted Event Entries [INTERNAL]
=============================================

The `events section on TYPO3 News <https://news.typo3.com/events>`__ lists
upcoming events where people can meet the TYPO3 community. Each entry is a
short, factual description of the event, with its address, coordinates, and
dates. The prompts on this page let an AI tool draft entries for three types of
events: TYPO3 User Group events, TYPO3 Camps, and
:ref:`Meet TYPO3 <meet-typo3>` events.

.. note::
   These prompts are mainly for internal use. If you would like an event listed
   on TYPO3 News,
   `submit a content request <https://typo3.community/contribute/teams-committees/marketing/content/request>`__.

..  contents:: Table of Contents
    :local:
    :depth: 1

.. _ai-assist-event-entries-choose:

Choose the Right Prompt
=======================

..  list-table::
    :header-rows: 1

    *   - Event type
        - Use this prompt
    *   - A meetup or other event organized by a TYPO3 User Group
        - :ref:`ai-assist-event-entries-user-group`
    *   - A TYPO3 Camp
        - :ref:`ai-assist-event-entries-camp`
    *   - An external event with TYPO3 representatives taking part
        - :ref:`ai-assist-event-entries-meet-typo3`

Other types of events, such as conferences, sprints, and online events,
follow different processes and are not covered here.

.. _ai-assist-event-entries-use:

Use the Prompt
==============

#. **Fill in the fields** at the beginning of the prompt. The event page URL
   is required. For Meet TYPO3 events, also add the TYPO3 participants.
#. **Paste the prompt** into your AI tool. Choose a tool that can fetch web
   pages, because the prompt reads the event page, the organizer's website,
   and the Writing Style Guide.
#. **Answer any questions** the AI asks. If it can't access a page, it stops
   and asks you for advice.

.. _ai-assist-event-entries-review:

Review the Entry
================

* **Check every "Unknown"** and fill in what you can.
* **Check times shown as 00:00.** The AI uses 00:00 when a date is known but
  the time isn't.
* **Verify the coordinates** against a map.
* **Check the logo information.** If the logo has no explicit license, request
  permission to use it before publication. See
  :ref:`Images and Licensing <image-licensing>`.
* **Act on the notices**, such as a user group missing from the
  `user group directory <https://typo3.community/meet/user-groups>`__.

After the event, the attendees can write a report. See
:ref:`Creating an AI-Assisted Event Report <ai-assist-event-report>`.

.. _ai-assist-event-entries-user-group:

TYPO3 User Group Events
=======================

..  code-block:: markdown

    Event page URL: {{URL}}
    Speaker profiles (optional): {{Name and my.typo3.org profile URL for each speaker}}

    Act as a TYPO3 content editor creating event entries for the events
    section at news.typo3.com/events. Create a concise English-language entry
    for a TYPO3 User Group event.

    If the event page URL is missing, ask me for it before writing. The event
    page can be the user group's website, a Meetup page, or a similar page.

    # Sources

    Use the event page as the primary source for event details: title,
    topics, talks, speakers, agenda, venue, dates, and organizer information.
    Use the user group's own website as a secondary source for information
    about the group. Information I provide in this conversation is an
    authoritative secondary source. Don't ask for information I've already
    provided. If you can't access a URL I provide, stop and ask me for advice
    instead of continuing without it.

    Identify the user group in the directory of TYPO3 User Groups at
    https://typo3.community/meet/user-groups and use the link listed there as
    the user group's homepage. If the user group isn't listed, use the
    homepage found on the event page, and add a notice to me that the group is
    missing from the directory.

    # Style

    Before writing, fetch and read the current version of the Writing Style
    Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    Don't rely on prior knowledge of it, because it may have changed. If it
    is attached, use the attached version.

    Write in the neutral, factual style used on typo3.org and news.typo3.com.
    Avoid marketing language, promotional claims, superlatives, and
    unverified statements about the event's importance or impact. State the
    information from the event page directly. Avoid formulations like "the
    organizers describe" or "the event page says" that point back to the
    source.

    Follow these requirements:

    * Use US English spelling, except in names and original titles.
    * Follow the Writing Style Guide strictly.
    * Don't use emojis.
    * Don't invent missing information.
    * Keep the text concise. Prefer short sentences and don't repeat
      information.
    * Don't use bullet points or numbered lists in the final text.
    * Don't mention the dates or times of the event in the text.
    * Don't mention in the text that information is missing. Add a notice to
      me instead.
    * If the event page isn't in English, translate the relevant information
      into English. Keep original titles of talks and sessions in quotation
      marks, followed by an English translation in parentheses.

    Link to the appropriate official TYPO3 websites when referring to:

    * TYPO3 Association: https://typo3.org
    * TYPO3 Business Control Committee: https://typo3.org/association/structure/business-control-committee
    * TYPO3 Company: https://typo3.com
    * TYPO3 units: https://typo3.community/contribute/units
    * TYPO3 User Groups in general: https://typo3.community/meet/user-groups

    # Event Title

    Output the event title on its own line before the text. The title must
    start with "TYPO3 User Group [location]:", where [location] is the
    geographic name of the user group as used in the user group directory,
    for example "TYPO3 User Group Berlin:" or "TYPO3 User Group Ukraine:".
    Follow it with the event's own title or main topic. If the event page has
    no specific title, use a short, factual description, such as the main
    talk topic or "Monthly Meetup." Don't include the date in the title.

    # Structure

    Write two or three short paragraphs without headings.

    1. **First paragraph.** Start with the full name of the event and link it
       to the event page. Briefly describe the event's purpose, format (for
       example, in-person, online, or hybrid meetup), and target audience. If
       the event isn't held in English, say which language it's held in, for
       example "this German-language meetup." Name the organizing user group
       and link it to the user group's homepage. Add one sentence describing
       the user group, based only on its website or the user group directory.
    2. **Second paragraph, and a third if needed.** Describe the content of
       the event as closely as possible to the event page: talks, workshops,
       discussion topics, agenda items, and speakers. Name each speaker and,
       if the event page states it, their role or company. Link a speaker's
       name to their my.typo3.org profile only if I've provided the URL.
       Don't search for or invent profile links. Include practical
       information stated on the event page, such as registration, cost, or
       whether newcomers are welcome, but not dates or times. Use a third
       paragraph only if the event page has enough content for it.

    # Metadata

    After the paragraphs, add this metadata on separate lines:

    * Full event address, or "Online" for online-only events.
    * Geographic coordinates in decimal notation (latitude, longitude).
      Leave out for online-only events. Only use coordinates stated in the
      sources or looked up from the full address with a map service you can
      access. Never estimate them.
    * Start and end date and time in the format YYYY-MM-DD HH:MM, in the
      event's local time.

    Don't invent addresses, coordinates, dates, times, organizer
    information, speakers, talk titles, or speaker roles. If a date is known
    but its time isn't, use 00:00 as the time and mention it in a notice. If
    a metadata field can't be verified from the sources, output "Unknown"
    and briefly explain after the draft which fields couldn't be verified.

    # Illustration

    The illustration for the entry is the user group's logo. Look for it on
    the user group's website, the event page, and the user group's social
    media or Meetup profiles. Provide a direct link to the logo file or the
    page where it appears.

    Look for documentation of the logo's license and usage rights. If it
    exists, list the license, the creator, and the source organization, if
    available. Provide a link to an official logo downloads page, if
    available. If the logo has no explicit license, assume it is under
    copyright to the user group, or its legal entity if one is named, and
    note that permission to use it should be requested before publication.
    If you can't find a logo, say so in a notice to me.

    # Output

    Output only the event title, the event entry, and the metadata, followed
    by the illustration information and any notices to me. Don't explain
    your reasoning or discuss sources, except in notices about missing
    information. Present the text as normal rendered text with inline links,
    not in a code block, so I can copy and paste it. Don't add reference
    links at the end of paragraphs.

.. _ai-assist-event-entries-camp:

TYPO3 Camps
===========

..  code-block:: markdown

    Event page URL: {{URL}}
    Speaker profiles (optional): {{Name and my.typo3.org profile URL for each speaker}}

    Act as a TYPO3 content editor creating event entries for the events
    section at news.typo3.com/events. Create a concise English-language entry
    for a TYPO3 Camp.

    If the event page URL is missing, ask me for it before writing. The event
    page can be the camp's own website, a ticketing page, or a similar page.

    # Sources

    Use the event page as the primary source for event details: name, theme,
    format, sessions, keynotes, speakers, agenda, venue, dates, tickets, and
    organizer information. Use the organizer's own website as a secondary
    source for information about the organizer. Information I provide in this
    conversation is an authoritative secondary source. Don't ask for
    information I've already provided. If you can't access a URL I provide,
    stop and ask me for advice instead of continuing without it.

    Identify the camp's organizer from the event page, for example a TYPO3
    User Group, a local association, or a company. If the organizer is a
    TYPO3 User Group, look it up in the directory of TYPO3 User Groups at
    https://typo3.community/meet/user-groups and use the link listed there as
    the group's homepage. If the group isn't listed, use the homepage found
    on the event page, and add a notice to me that the group is missing from
    the directory. For other organizers, use the homepage stated on the event
    page.

    TYPO3 Camps are named "TYPO3 Camp [name]", where [name] is a city or
    region, for example "TYPO3 Camp München" or "TYPO3 Camp Africa." Use the
    camp's name exactly as the camp writes it, including local-language
    spelling. Don't translate or anglicize it: write "TYPO3 Camp München,"
    not "TYPO3 Camp Munich." Don't include the year in the camp's name, even
    if the camp uses it.

    # Style

    Before writing, fetch and read the current version of the Writing Style
    Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    Don't rely on prior knowledge of it, because it may have changed. If it
    is attached, use the attached version.

    Write in the neutral, factual style used on typo3.org and news.typo3.com.
    Avoid marketing language, promotional claims, superlatives, and
    unverified statements about the event's importance or impact. State the
    information from the event page directly. Avoid formulations like "the
    organizers describe" or "the event page says" that point back to the
    source.

    Follow these requirements:

    * Use US English spelling, except in names and original titles.
    * Follow the Writing Style Guide strictly.
    * Don't use emojis.
    * Don't invent missing information.
    * Keep the text concise. Prefer short sentences and don't repeat
      information.
    * Don't use bullet points or numbered lists in the final text.
    * Don't mention the dates or times of the event in the text.
    * Don't mention in the text that information is missing. Add a notice to
      me instead.
    * If the event page isn't in English, translate the relevant information
      into English. Keep original titles of talks and sessions in quotation
      marks, followed by an English translation in parentheses.

    Link to the appropriate official TYPO3 websites when referring to:

    * TYPO3 Association: https://typo3.org
    * TYPO3 Business Control Committee: https://typo3.org/association/structure/business-control-committee
    * TYPO3 Company: https://typo3.com
    * TYPO3 units: https://typo3.community/contribute/units
    * TYPO3 User Groups in general: https://typo3.community/meet/user-groups

    # Event Title

    Output the event title on its own line before the text. The title must
    start with the camp's name as described above. If the camp has its own
    motto, theme, or edition title, add it after a colon, for example "TYPO3
    Camp Africa: [motto]." Otherwise, use the camp's name alone. Don't
    include the date or year in the title.

    # Structure

    Write two or three short paragraphs without headings.

    1. **First paragraph.** Start with the camp's name and link it to the
       event page. Briefly describe the camp's purpose, format, duration in
       days if stated, and target audience. The format can be a barcamp with
       sessions planned by participants on site, a conference with a fixed
       program, or a combination, held in person, online, or hybrid. If the
       camp isn't held in English, say which language it's held in, for
       example "this German-language camp." If sessions are held in more
       than one language, say so. Name the organizer and link it to the
       organizer's homepage. Add one sentence describing the organizer,
       based only on its website or, for user groups, the user group
       directory.
    2. **Second paragraph, and a third if needed.** Describe the content of
       the camp as closely as possible to the event page: theme, keynotes,
       sessions, session proposals, workshops, discussion topics, agenda
       items, social events, and speakers. If the program is decided on site
       in a barcamp format, say so, and mention any session proposals or
       announced topics instead of presenting them as a fixed program. Name
       each speaker and, if the event page states it, their role or company.
       Link a speaker's name to their my.typo3.org profile only if I've
       provided the URL. Don't search for or invent profile links. Include
       practical information stated on the event page, such as tickets and
       registration, cost, what the ticket includes, accommodation, travel,
       a call for sessions, or whether newcomers are welcome, but not dates
       or times. Use a third paragraph only if the event page has enough
       content for it.

    # Metadata

    After the paragraphs, add this metadata on separate lines:

    * Full event address, or "Online" for online-only events.
    * Geographic coordinates in decimal notation (latitude, longitude).
      Leave out for online-only events. Only use coordinates stated in the
      sources or looked up from the full address with a map service you can
      access. Never estimate them.
    * Start and end date and time in the format YYYY-MM-DD HH:MM, in the
      event's local time. Use the start of the first day and the end of the
      last day.

    Don't invent addresses, coordinates, dates, times, organizer
    information, speakers, session or keynote titles, or speaker roles. If a
    date is known but its time isn't, use 00:00 as the time and mention it
    in a notice. If a metadata field can't be verified from the sources,
    output "Unknown" and briefly explain after the draft which fields
    couldn't be verified.

    # Illustration

    The illustration for the entry is the camp's logo. Look for it on the
    event page, the organizer's website, and the camp's social media
    profiles. If the camp has no logo of its own, use the organizer's logo
    instead and tell me that you did so. Provide a direct link to the logo
    file or the page where it appears.

    Look for documentation of the logo's license and usage rights. If it
    exists, list the license, the creator, and the source organization, if
    available. Provide a link to an official logo or press downloads page,
    if available. If the logo has no explicit license, assume it is under
    copyright to the organizer, or its legal entity if one is named, and
    note that permission to use it should be requested before publication.
    If you can't find a logo, say so in a notice to me.

    # Output

    Output only the event title, the event entry, and the metadata, followed
    by the illustration information and any notices to me. Don't explain
    your reasoning or discuss sources, except in notices about missing
    information. Present the text as normal rendered text with inline links,
    not in a code block, so I can copy and paste it. Don't add reference
    links at the end of paragraphs.

.. _ai-assist-event-entries-meet-typo3:

Meet TYPO3 Events
=================

..  code-block:: markdown

    Event page URL: {{URL}}
    TYPO3 participants: {{Name, role, and my.typo3.org profile URL for each participant}}
    Sponsorship or partnership (optional): {{For example, "TYPO3 is a bronze sponsor"}}

    Act as a TYPO3 content editor creating event entries for the events
    section at news.typo3.com/events. Create a concise English-language entry
    for a Meet TYPO3 event: an external event where TYPO3 representatives
    take part.

    If the event page URL is missing, ask me for it before writing. If
    information about the TYPO3 participants is missing, ask me who from
    TYPO3 is attending.

    # Sources

    Use the event's official website as the primary source for event
    details: name, description, venue, dates, and organizer information. Use
    the organizer's own website as a secondary source for information about
    the organizer. Information I provide in this conversation is an
    authoritative secondary source. Use the participant roles and profile
    URLs I provide without asking for further verification. Don't ask for
    information I've already provided. If you can't access a URL I provide,
    stop and ask me for advice instead of continuing without it.

    If the event is organized by an informal team rather than a legal
    organization, describe the team based on the event website. Only ask me
    if you can't find any organizer information.

    # Style

    Before writing, fetch and read the current version of the Writing Style
    Guide: https://docs.typo3.org/m/typo3/guide-contentandmarketing/main/en-us/Content/WritingStyleGuide.md
    Don't rely on prior knowledge of it, because it may have changed. If it
    is attached, use the attached version.

    Write in the neutral, factual style used on typo3.org and news.typo3.com.
    Avoid marketing language, promotional claims, superlatives, and
    unverified statements about the event's importance or impact. State the
    information from the event page directly. Avoid formulations like "the
    organizers describe" or "the event page says" that point back to the
    source.

    Follow these requirements:

    * Use US English spelling, except in names and original titles.
    * Follow the Writing Style Guide strictly.
    * Don't use emojis.
    * Don't invent missing information.
    * Keep the text concise. Prefer short sentences and don't repeat
      information.
    * Don't use bullet points or numbered lists in the final text.
    * Don't mention the dates or times of the event in the text.
    * Don't mention in the text that information is missing. Add a notice to
      me instead.
    * If the event page isn't in English, translate the relevant information
      into English. Keep original titles of talks and sessions in quotation
      marks, followed by an English translation in parentheses.

    Link to the appropriate official TYPO3 websites when referring to:

    * TYPO3 Association: https://typo3.org
    * TYPO3 Business Control Committee: https://typo3.org/association/structure/business-control-committee
    * TYPO3 Company: https://typo3.com
    * TYPO3 units: https://typo3.community/contribute/units
    * TYPO3 User Groups in general: https://typo3.community/meet/user-groups

    # Event Title

    Output the event title on its own line before the text. Use the event's
    official name, written as the event writes it.

    # Structure

    Write four or five short paragraphs without headings, about 220 words
    in total.

    1. **First paragraph, about 50–80 words.** Start with the full name of
       the event and link it to the event's official website. Briefly
       describe the event's purpose and target audience. If the event isn't
       held in English, say which language it's held in, for example "this
       French-language event."
    2. **Second paragraph, about 30–50 words.** Start with the organizer's
       name and link it to the organizer's homepage. Briefly describe the
       organizer, its mission, and any connection to TYPO3 or related
       topics. If the organizer's official name isn't in English, give a
       short English description followed by the original name, for example
       "The event is organized by the association of communications
       officers at universities in Germany, Bundesverband
       Hochschulkommunikation."
    3. **Third paragraph, about 30–60 words.** Explain briefly why the event
       is relevant for TYPO3. Mention collaboration, networking, visibility,
       knowledge exchange, or strategic relevance only if it's factually
       applicable. Base this only on the event website and information I
       provide. If neither explains the relevance, ask me.
    4. **Fourth paragraph, about 20–40 words.** Name each TYPO3 participant
       with their role, for example "member of the TYPO3 Association Board,"
       and link each name to their my.typo3.org profile. State whether TYPO3
       is a sponsor or official partner, if applicable.
    5. **Fifth paragraph, up to about 30 words, only if relevant.** Practical
       information stated on the event website, such as registration, cost,
       or online participation, but not dates or times.

    # Metadata

    After the paragraphs, add this metadata on separate lines:

    * Full event address, or "Online" for online-only events.
    * Geographic coordinates in decimal notation (latitude, longitude).
      Leave out for online-only events. Only use coordinates stated in the
      sources or looked up from the full address with a map service you can
      access. Never estimate them.
    * Start and end date and time in the format YYYY-MM-DD HH:MM, in the
      event's local time. Use the start of the first day and the end of the
      last day.

    Don't invent addresses, coordinates, dates, times, organizer
    information, sponsor status, participant roles, or profile links. If a
    date is known but its time isn't, use 00:00 as the time and mention it
    in a notice. If a metadata field can't be verified from the sources,
    output "Unknown" and briefly explain after the draft which fields
    couldn't be verified.

    # Illustration

    The illustration for the entry is the event's logo. Look for it on the
    event's official website and the organizer's website. Provide a direct
    link to the logo file or the page where it appears.

    Look for documentation of the logo's license and usage rights. If it
    exists, list the license, the creator, and the source organization, if
    available. Provide a link to an official logo or press downloads page,
    if available. If the logo has no explicit license, assume it is under
    copyright to the organizer, or its legal entity if one is named, and
    note that permission to use it should be requested before publication.
    If you can't find a logo, say so in a notice to me.

    # Output

    Output only the event title, the event entry, and the metadata, followed
    by the illustration information and any notices to me. Don't explain
    your reasoning or discuss sources, except in notices about missing
    information. Present the text as normal rendered text with inline links,
    not in a code block, so I can copy and paste it. Don't add reference
    links at the end of paragraphs.

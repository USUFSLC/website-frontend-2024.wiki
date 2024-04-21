## Introduction

This document is a formal specification for the Club Website.

### Definitions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
[RFC2119](https://www.rfc-editor.org/rfc/rfc2119) when, and only when,
they appear in all capitals, as shown here.

The following terms, when capitalized as shown, are defined as follows:

* **FSLC** or **Club**: The USU Free Software and Linux Club
* **FSLC/Club Website**: The main website which SHALL run at `linux.usu.edu`
  with no further subdomains prepended.
* **FSLC/Club Website API**: The API associated with the main website, which
  provides routes for use by applications.
* **Discord Server**: The Discord Server with ID 618614085725978624.

### Philosophy

The primary philosophy of the Club Website is that of **maintainability**.

There have been three prior incarnations of the club website,
each written by one primary individual,
using frameworks and tooling that, although niche,
were appealing to them at the time.
However, the niche nature of these tools leads to problems
with long-term maintainability.

Through the iterations of the website,
important features have been added,
the availability of which have become integral to the club's identity.
As a consequence, if these features are not available,
a part of our identity is lost.
For this reason, continuity and reliability of the service
should be paramount among design considerations.

In an effort to guarantee the continued uptime of these crucial services
and create an enduring tradition of open-source collaboration
among the various club members,
the website will be reinstituted as a community project.

## Software Stack

The exact choice of software is not defined in this specification,
however, the following design considerations are given:

1. CodeTriangle has set up a Debian server meant for hosting the Club Website.
   Debian was chosen because it is the interface most users will be familiar with.
2. In order to increase the breadth of potential contributors,
   the website SHOULD be written in languages taught at USU
   in entry-level Computer Science classes.
   This limits us to Python, Java, and JavaScript.
   Java is a bad choice for hopefully obvious reasons.
   Either Python or JavaScript should be chosen for the backend.
   TypeScript is also okay because it is easy to learn with knowledge of JS
   and is infinitely more maintainable.
3. "Trendy" software SHOULD be avoided.
   As said by Valence, we should be looking for:
   > [software] with a large community with actively maintained libraries and patterns that are mature
   > (have existed for a considerable amount of time and are not constantly changing).

Critical decisions about the software stack SHOULD be made
by running polls on the Discord Server
among those who are interested in actively contributing to the website.

## User Needs

There are two important groups of users:

* **Admins** are Club leadership or other users who can create events, start recordings,
  and perform other priveleged operations on the site.
* **Viewers** are unpriveleged users.

## Data Types

The data types defined by this section SHALL be included in the database.
They also SHALL have native types in the framework language.

### Calendar Event

The Calendar Event type SHALL contain the following information:

* A title
* A description
* A beginning date and time
* Optionally, an associated stream.

## Functional Description

The following services are REQUIRED:

* The index page, serving as a hub.
* The calendar, which contains a list of upcoming events.
* The streaming service, including an interface for both for broadcasters and watchers.
* The anonymous suggestion box, where users can submit private comments or concerns.

Additionally, the following services are RECOMMENDED:

* The Announcement Bot, for automatic publishing of event announcements.

### All pages

All pages on the Club Website SHOULD be uniformly styled.
This specification does not impose any details about the styling,
but please note that previous iterations of the club website
have had a terminal-style aesthetic.

All pages SHALL contain a link in a navbar, dropdown menu,
or other similar structure,
to important pages on the Club Website,
including authenticated routes for admins.

### Index Page

The index page is the most important page of the Club Website.
It page MUST include the following information:

* A link to the Discord Server.
* The typical day of the week, time of day, and location of meetings.
* A brief explanation of the Club and its goals.
* Other relevant information to help those unfamiliar with the Club to locate it.

The following information is RECOMMENDED:

* Basic information about the next upcoming event and a link to its event page.

The following information is OPTIONAL:

* Whether or not a stream is ongoing, and a link to it if one is.

### Calendar View

In the main calendar view, users are presented with a monthly calendar,
which SHALL show each day individually. Users MUST be able to tell at a glance
on which days of the month events will occur or have occurred.
The main calendar view SHALL provide access to basic information
about each calendar event,
and it SHALL also link to the event view page for that event.

### Event View Pages

The event view page for a calendar event SHALL provide a summary
of relevant information for the event.
If the event has no associated stream,
Admins SHALL be presented with the option to start a stream and add it to the event.
This link redirects to the stream creation page.

### Event Creation Page

The event creation page, accessible only to admins, allows the creation of events.
It SHALL have a field for each attribute of an event,
except for the stream.

When submitted, the event SHALL be created and added to the calendar.

### Stream View

The stream view SHALL include a browser-native element
allowing users to watch the current live stream, if one is happening..
It SHALL also provide the user with a link to the stream archive.

To admins, it SHALL also provide a link to the stream creation page.

### Stream Archive

The stream archive SHALL list all events with an attached stream
in chronological order of when they occurred.

### Stream Creation Page

The stream creation page, accessible only to admins, allows the creation of streams.
It SHALL provide adequite instructions on how to initialize a stream
for those unfamiliar with video streaming architecture.

It MAY additionally indicate whether the stream is online.

### Anonymous Suggestion Box

The Website Comments Box SHALL present the user with a textbox
into which concerns can be written.
When submitted, these comments SHALL be posted using
discord [webhooks](https://discord.com/developers/docs/resources/webhook)
to a chat in the Discord Server only accessible to club leadership.
This page MUST NOT send any further identifying information.
These messages MUST NOT overflow Discord's internal buffer
of 2000 characters for messages.

### Announcement Bot

Using [webhooks](https://discord.com/developers/docs/resources/webhook),
this OPTIONAL service, if implemented, SHALL send notifications
to the Discord Server at a certain time before events occur
reminding users of the events. The notifications MUST include all the information
about the event. It SHOULD NOT include more information than necessary.

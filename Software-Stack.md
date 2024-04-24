This page includes a list of thoughts by myself and others
concerning different elements of the software stack for the Club Website.

# Full-Stack Frameworks

If we choose one of these, there will be no obvious split between frontend and backend.
Styling is still up to us to decide.

## React-based

It is not recommended to use vanilla React these days;
instead, the React developers recommend using one of two backend frameworks
that integrate with React components.

### Next.js

* **Initial release**: October 25, 2016
* **Most recent minor version bump**: April 11, 2024 (Version 14.2)
* **Rendering model**: React

Next.js is a very popular framework based on React,
and it seems to be *the* framework for this purpose.
It is used by a lot of businesses.
The ecosystem seems to be decently mature.

### Remix

* **Initial release**: November 22, 2021
* **Most recent minor version bump**: April 23, 2024 (Version 2.9)
* **Rendering model**: React

Remix is the alternative option for a React-based server.
It is younger than Next.js, but smaller and simpler
and therefore it might be easier for everyone to learn.

## Not React-based

### Nuxt

* **Initial release**: January 8, 2018
* **Most recent minor version bump**: March 17, 2024 (Version 3.11)
* **Rendering model**: Vue

Nuxt uses Vue for all of its rendering.
A distinct benefit of this fact is that many of us learned Vue
in the web dev class, so there may be less friction.

There are some notable downsides, however.
* First, Vue is not as popular as React or Angular.
* Second, there is no guarantee that web dev will continue to use Vue.
* Third, in a spot of unfortunate timing, Nuxt v3.11 is
  "possibly the last minor release before Nuxt v4"
  according to the [release notes](https://github.com/nuxt/nuxt/releases/tag/v3.11.0).
  The devs [claim](https://nuxt.com/blog/looking-forward-2024)
  that Nuxt 4 will have only "thoughtful" breaking changes
  and that they will provide straightforward automated migrations.
  Still, no migration is better than an automated migration,
  so it may be best to skip out on this one.

# Server-side

If we go with one of these, rendering will either be server-side
or we will have to bring a separate frontend on-board.
We'll want to use languages that CS students will generally know how to help.
That means Javascript or Python (**not Java**).

## Javascript

JS/TS servers have the distinct advantage of being written
in the same language as you will use for the frontend.
This encourages better code reuse across the two portions of the website.

### Express.js

* **Initial release**: November 16, 2010
* **Most recent minor version bump**: March 20, 2024

The canonical JS web framework.
Express is the foundation on which many other frameworks build.
Two apt words for Express are fast and stable.

If we were to choose this, or any other small framework,
that leaves many of the details
that other, heavier frameworks use,
up to us to implement.
On the one hand, that's a lot more to maintain,
but on the other hand, we can provide it ourselves
and therefore have more control.

### Nest.js

* **Initial release**: 2017?
* **Most recent minor version bump**: December 18, 2023 (Version 4.19)

One of the oldest server-side frameworks out there
that is still seeing significant use to this day.
Its focus on dependency injection
does a great deal to keep the data model maintainable.
It provides all the utilities Express.js does not ship with.

Its model mirrors the Java library Spring,
which is a model that more and more frameworks are based on.
Using Nest would help to understand this structure.

## Python

Python is great because it is the first language taught in college
and it probably will remain that way for a good long while.

Python's ecosystem is also less prone to the hype cycles
that dominate JavaScript frameworks.

### Flask

* **Initial release**: April 1, 2010
* **Most recent minor version bump**: September 30, 2023 (Version 3.0)

Flask is a self-proclaimed web microframework.
It provides just the slightest bit more than Express,
with routing as well as templating through Jinja2.
Flask is extremely stable at this point.
Even with the recent advent of Flask 3,
the API has not changed significantly.

### Django

* **Initial release**: July 21, 2005

Django versions 3, 4, and 5 are all simultaneously maintained.
Many of us learned Django in web dev.
I would also not depend on this sticking around in that curriculum either.
Django is also the *most* restrictive of any of the backend or full-stack
frameworks discussed here as nearly everything must be done exactly one way.
Django is also seemingly perpetually unpopular with everyone who uses it
and migrations between Django versions are not known for being smooth.

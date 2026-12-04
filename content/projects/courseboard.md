---
title: Courseboard
order: 2
ini: CB
shape: clover
tone: teal
glyph: messages
category: web
categoryLabel: Full-Stack Web Application
kind: Web app
tagline: Full-stack web app · SvelteKit + MongoDB
primary: true
featured: true
blurb: A course discussion platform where students track their academic history, ask questions, and share structured course reviews, with live updates over WebSockets and MongoDB behind it.
shortBlurb: A course discussion app with questions, structured reviews, private academic history, and live updates, built on SvelteKit and MongoDB.
stack: [SvelteKit, Svelte 5, TypeScript, MongoDB, Socket.IO, Clerk, Tailwind CSS, Paraglide JS, Cloudflare R2, Render]
featuredStack: [SvelteKit, MongoDB, Socket.IO]
techs: [TypeScript, Svelte]
repo: https://github.com/Mystery2099/courseboard
status: In active development, hosted on Render

links:
  - label: Live site
    href: https://courseboard.mathewtech.us
    caption: Invitation required

screenshots:
  - src: /projects/courseboard/question-accepted-answer.png
    alt: A question in the CISY 8503 course space, with a reply marked as the accepted answer and a reply box below it
  - src: /projects/courseboard/course-reviews.png
    alt: The Reviews view of a course, showing average workload, would-take-again percentage, filters, and two structured reviews
  - src: /projects/courseboard/questions-dark.png
    alt: The Questions view of a course in dark mode, with Active, Newest, and Unanswered tabs and a list of questions

facts:
  Framework: SvelteKit
  Language: TypeScript
  Data: MongoDB Atlas
  Hosting: Render

stackGroups:
  Frontend: [Svelte 5, Tailwind CSS, Bits UI, shadcn-svelte, TanStack Query, Paraglide JS]
  Server: [SvelteKit, TypeScript, Zod, Clerk, Socket.IO, markdown-it]
  Data: [MongoDB Atlas, Cloudflare R2]
  Testing & ops: [Vitest, Playwright, GitHub Actions, Render]

diagram:
  label: "Diagram: the SvelteKit app serves both an HTTP API and server-rendered pages, which reach MongoDB Atlas through the same application services"
  top:
    name: sveltekit app
    note: Sessions, permissions, live updates
  middle:
    - name: http api
      note: JSON routes for any client
    - name: server pages
      note: Call services directly
  bottom:
    name: mongodb atlas
    note: Through shared services and repositories
---

Courseboard is a course discussion platform I'm building for my NoSQL Database Lab in Applied Database Management. Students record which courses they've taken or plan to take, ask questions, start discussions, and leave structured reviews, all organized around one space per course. Discord inspired some of the navigation, but I wanted the course information to stay useful even when nobody's actively chatting. It isn't finished yet, but it's the project I'm proudest of right now.

The live site is invite-only, so the course content isn't public. If you'd like to try it, [get in touch](/contact) and I'll send you an invite link. Everything in it is fictional sample data.

## Features

- Invitation-only access tied to a verified email address, so a sign-in account alone doesn't grant access
- One space per course with Overview, Questions, Reviews, and Discussion views
- Academic history entries (Planning, Taking, or Took) that are private by default, with terms, repeated attempts, and private notes
- Questions where the author can mark an accepted answer, plus discussions with one level of replies
- One structured review per person per course, with workload, term, and whether they'd take it again, and course statistics from published reviews
- Course and post search, and people filtering that never matches on hidden history
- Live updates over WebSockets for new posts, replies, reviews, reactions, mentions, and locked threads
- Safe Markdown, link previews, draft recovery, and up to two images per question, discussion, or reply, stored in a private Cloudflare R2 bucket
- Course moderators who can lock threads and remove posts, and administrators with a moderation log
- English and Spanish, keyboard shortcuts, and light and dark themes

## Architecture

It's one SvelteKit application, but with a clear line between client and server. Reads and writes go through an HTTP API backed by application services and repositories, and server-rendered pages call those same services directly instead of making requests to their own API. That keeps permissions, validation, and database access on the server, and would let a mobile or desktop client use the same API later. MongoDB Atlas stores the data, with indexes built around the queries the app actually runs, text indexes for search, and aggregations for review statistics. Clerk handles sign-in, and Socket.IO pushes changes to everyone viewing a course or thread after they're saved.

## Challenges

### Keeping private history private

Students can keep their academic history private, but people search, review statistics, and profiles all touch that data. Hiding it in the interface wasn't enough, so every read of academic history used by search includes a visibility filter, and the index is built around it. A private entry can't match a filter, count toward a result, or show up in a snippet, and not even administrators can read someone else's private history through the app.

### Live updates that don't get in the way

New posts and replies arrive over WebSockets, but content jumping around while someone is reading is frustrating. New activity waits behind a notice until the reader is ready for it, and the app refreshes its data after reconnecting so nothing is missed while the connection was down.

### Staying free

Everything had to run without a payment method on file. That meant MongoDB Atlas's free tier, Render's free plan with its cold starts, and Cloudflare R2 for images, and it ruled out some services I would otherwise have used. I accepted the slower first load after Render goes to sleep as a tradeoff.

## Status

Courseboard is in active development and hosted at courseboard.mathewtech.us. The core course workflow works, including invitations, academic history, discussions, reviews, search, moderation, and live updates. Linting, type checks, server tests, and the build run in GitHub Actions, and Render only deploys after they pass. Images on reviews are still planned, and content reports are written up for a production version rather than built.

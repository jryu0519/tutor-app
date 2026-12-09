# Vision

## The problem

Jaeson tutors kids in physics and already uses a simple personal app that pre-plans each
session and marks which concepts a student struggled with so they can be re-quizzed later.
Real sessions rarely go to plan: homework isn't finished, or a concept takes twice as long
as expected. Existing tools are rigid about that, and nothing connects what happens between
sessions (homework) to what happens in them.

## Goal

An app good enough that other tutors would want to switch to it.

## Users

- **Tutors**: plan sessions, run them, track what each student struggles with.
- **Students**: do homework between sessions, get help, flag what they need the tutor for.

## Core features

1. **Session planning**: pre-plan a session's topics and problems per student.
2. **Flexible session mode**: a "what to do now" view during the session that adapts when
   homework is unfinished or a concept runs long (push items to next time, swap in review).
3. **Struggle tracking and re-quiz**: mark concepts a student struggled with; the app
   resurfaces them as quiz items in later sessions.
4. **Student homework with AI step-by-step help**: students can get a step-by-step
   breakdown of a problem.
5. **"Ask teacher for help" flag**: a student flags a homework problem, and it shows up in
   the tutor's plan for the next session.
6. **Concept rundowns**: a short summary per topic the tutor or student can pull up.

## Design principles

- Minimal and sleek. Every screen should answer "what do I do right now?"
- Fast during a live session: few clicks, nothing that makes the tutor look away for long.
- Flexible over rigid: plans are suggestions, not schedules.

## Open questions

Tutor interviews (Dec 9 to 14) should answer these. Interview questions are in the
[tutor interview questions doc](https://claude.ai/artifact/VAtUTGWoTZ8GBLwVu2r8yC); notes
go in [tutor-interviews.md](tutor-interviews.md).

- Which of the core features would actually make a tutor switch?
- How do tutors plan today, and how much do they adjust mid-session?
- What do tutors want from AI homework help, and what worries them about it?

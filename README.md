<!-- You're reading the source. We'd get along: contact@shashankdhiman.in -->

<p>
<a href="https://shashankdhiman.in/work/proctoring-system">
  <picture>
    <source media="(max-width: 600px)" srcset="art/header-phone.svg">
    <img src="art/header.svg" width="100%" alt="I build backends that don't break when hundreds of people show up. An animated drawing: with the first design, five students fill the server. With the final design, each laptop checks its own camera, 200+ students join, and the same server stays steady.">
  </picture>
</a>
</p>

I'm Shashank, a backend and AI engineer at Masters' Union in Gurugram, India. That drawing is a true story: our first exam system hit 100% at five students. **[Run the exam yourself](https://shashankdhiman.in/work/proctoring-system)** and break it the way I did.

### Every number opens its proof

<details>
<summary><b>200+ students</b> in one live exam, on one server</summary>
<br>

| Before | After |
| --- | --- |
| 5 students, server at 100% | 200+ students, server steady |

The server was opening every video frame to check it. I moved that check into each student's browser, so the server only passes video along. [Read the case study](https://shashankdhiman.in/work/proctoring-system)

</details>

<details>
<summary><b>110 ms</b> from a flag to the reviewer's screen</summary>
<br>

| | Before | After |
| --- | --- | --- |
| Time to reach the screen | 820 ms | 110 ms |
| Tiles redrawn per flag | 200 | 1 |

Live scores moved outside React's state, so one student's flag redraws one tile. [See the results](https://shashankdhiman.in/work/proctoring-system#results)

</details>

<details>
<summary><b>70% faster</b> chat replies from the server</summary>
<br>

Redis now answers the questions chat asks most: who is online, what is unread, and which conversations to list. Database load fell by about 40%. [Read the case study](https://shashankdhiman.in/work/messaging-system)

</details>

<details>
<summary><b>3 AI features</b> in production, behind one gateway</summary>
<br>

Exam summaries for reviewers, a class-notes assistant, and creating assignments by chatting. If a model goes down, the gateway retries and moves to a backup. [Read the case study](https://shashankdhiman.in/work/ai-features)

</details>

### Things to press

- **[Try to get flagged.](https://proctoring.shashankdhiman.in)** Take a short quiz while your browser watches for a second face or wandering eyes. The video never leaves your machine.
- **[Switch off an AI model.](https://shashankdhiman.in/world/index.html)** My career is also a 3D world you can walk around. Pull the lever at the AI Desk, then fix what breaks.

### On my desk

**[Tracklane](https://github.com/dhimanshashank/TrackLane)**, a work record for developers: what you did, why, on which branch, and what's left. It's early, and I'm building it in public.

---

[Website](https://shashankdhiman.in) · [Resume](https://shashankdhiman.in/resume) · [LinkedIn](https://www.linkedin.com/in/shashankdhiman-in/) · [contact@shashankdhiman.in](mailto:contact@shashankdhiman.in) · I reply within a day

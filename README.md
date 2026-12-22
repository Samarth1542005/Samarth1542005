<a href="https://samarthraut.netlify.app/">
  <img src="./assets/cover.png" width="100%" alt="Samarth Raut, full-stack developer and AI &amp; Data Science student in Pune. Open my interactive portfolio." />
</a>

<p align="center">
  <a href="https://samarthraut.netlify.app/"><strong>Open my portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/samarth-raut-028835281/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://samarthraut.netlify.app/resume.pdf">Résumé</a> &nbsp; · &nbsp;
  <a href="mailto:rautsamarth282@gmail.com?subject=Project%20enquiry"><strong>Work with me</strong></a>
</p>

## Pick a project

I’m Samarth, a full-stack developer studying AI &amp; Data Science at **PICT Pune**. Give me a messy workflow and I’ll usually start by asking, *“Can you show me the part you have to do twice?”*

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://alphasignal-tau.vercel.app/"><img src="./assets/alphasignal.webp" width="100%" alt="Open AlphaSignal, showing a Reliance price chart and its technical indicators" /></a>
      <h3>01 &nbsp; AlphaSignal</h3>
      <p><strong>Good news. Falling stock. Why?</strong></p>
      <p>Pick a ticker and compare the price chart with the headlines. I put FinBERT’s reading of the news next to a seven-day forecast so you can spot when the two disagree.</p>
      <p><a href="https://alphasignal-tau.vercel.app/">Live app</a> · <a href="https://samarthraut.netlify.app/projects/alphasignal">How it works</a> · <a href="https://github.com/Samarth1542005/alphasignal">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://patient-management-system-six-teal.vercel.app/"><img src="./assets/medicare.webp" width="100%" alt="Open MediCare, showing the appointment calendar and patient portal" /></a>
      <h3>02 &nbsp; MediCare</h3>
      <p><strong>Where’s last month’s prescription?</strong></p>
      <p>I built both sides of a clinic visit. A patient books a slot, the doctor sees it on their schedule, and the patient can find the prescription again after the visit.</p>
      <p><a href="https://patient-management-system-six-teal.vercel.app/">Live app</a> · <a href="https://samarthraut.netlify.app/projects/medicare">How it works</a> · <a href="https://github.com/Samarth1542005/patient-management-system">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="#inside-deepshield"><img src="./assets/deepshield.svg" width="100%" alt="DeepShield film poster. Sixth out of 400+ teams at IgnitionVerse. Jump to the model notes." /></a>
      <h3>03 &nbsp; DeepShield</h3>
      <p><strong>What gave the fake away?</strong></p>
      <p>Our hackathon team built a detector that explains what looked or sounded suspicious. We placed <strong>6th out of 400+ teams</strong> at IgnitionVerse.</p>
      <p><a href="#inside-deepshield">See the clues ↓</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://samarthraut.netlify.app/"><img src="./assets/scrapbook.svg" width="100%" alt="Open my personal portfolio, a red scrapbook with a ticket from Pune" /></a>
      <h3>04 &nbsp; Personal portfolio</h3>
      <p><strong>Go ahead, mess up the photos.</strong></p>
      <p>I turned my work into a scrapbook with a little bit of Pune tucked inside. Drag a project photo, open a case study, or pick what you’d like me to build.</p>
      <p><a href="https://samarthraut.netlify.app/#work">Flip through it</a> · <a href="https://github.com/Samarth1542005/Portfolio-">Code</a></p>
    </td>
  </tr>
</table>

## A two-line mystery from NexFellow

During my internship at **PHICSIT InfoTech**, I worked on [NexFellow](https://nexfellow.com/). One of the trickiest bugs was a request that reached the server but missed its handler. Here’s a tiny version you can solve in your head.

```js
router.get("/:slug", showCommunity)
router.get("/quizzes", listQuizzes)
```

**You request `GET /quizzes`. Which handler runs first?**

<details>
<summary><strong>Reveal the answer</strong></summary>

`showCommunity` gets first dibs. Express checks routes in order, and `quizzes` is a perfectly valid value for `:slug`. If that handler sends a response, the quiz handler never runs.

Put the specific route first. I’d also test a real community slug alongside `/quizzes` so the fix keeps both paths working.

On NexFellow I fixed route conflicts and mismatched API prefixes across the feed, quizzes and communities. I also built the signup flow so people could go back a step without losing their answers.

</details>

<details>
<summary><strong>Another build at PHICSIT · Can the leaderboard update itself?</strong></summary>

For the Campus Ambassador Portal, I designed the data model and built the API that records activity. A background job turns those records into rankings, so nobody has to recalculate the board by hand. I used Prisma and SQL for the activity logs and role-based permissions to control who could change them.

</details>

### Inside DeepShield

A frame can look convincing until you check the edges of a face. A voice can give you an entirely different clue. Here’s how our team split up the problem.

- **Picture** · We checked facial landmarks, skin texture and blending artifacts alongside two vision models, ViT and SigLIP.
- **Sound** · A separate wav2vec 2.0 model checked the audio for signs of a synthetic voice.
- **Explanation** · We used Llama to put the findings into plain language so someone could question the verdict.

<details>
<summary><strong>Open my notebook · Tech choices and coding practice</strong></summary>

| What I built | What I reached for |
| --- | --- |
| AlphaSignal’s research dashboard | React, FastAPI, TensorFlow, FinBERT, PostgreSQL |
| MediCare’s booking and records flow | React, Node.js, Express, Prisma, Supabase |
| MediCare’s report analysis feature | MedGemma for PDFs and X-rays |
| The draggable portfolio | Next.js, TypeScript, Motion, Tailwind CSS, Netlify |

I’m in the **PICT class of 2027**. Between builds, I’ve solved **400+ problems** on [LeetCode](https://leetcode.com/u/SamarthRaut154/) and reached a peak rating of **1572** on [CodeChef](https://www.codechef.com/users/samarth_raut).

</details>

---

### What’s the one thing your team still does by hand?

I’m open to freelance projects and full-stack or AI engineering roles. If you’re planning a booking portal, a dashboard or a new feature for an existing app, tell me how the work gets done today. A rough sketch is plenty.

**[Start a project](mailto:rautsamarth282@gmail.com?subject=Project%20enquiry&body=Hi%20Samarth%2C%0A%0AToday%20we%20do%20this%20by%20hand%3A%20%0AWe%20want%20to%20make%20it%20easier%20for%3A%20%0AIdeal%20timeline%3A%20)** &nbsp; · &nbsp; [See what I build](https://samarthraut.netlify.app/#services) &nbsp; · &nbsp; [rautsamarth282@gmail.com](mailto:rautsamarth282@gmail.com)

# Meetly AI — Walkthrough Script

**Runs about 5:04 at a normal speaking pace. Hard limit is 5:00.**
Camera on the whole time. Keep this open on a second screen.

---

## ⏱ Before you hit record

- [ ] **Deployed link** open in the browser — not localhost
- [ ] **API key saved** on the deployed backend (Settings → AI). Test it once.
- [ ] **One short test recording already done** on the deployed site, so you know it works
- [ ] A **Zoom / Meet call with yourself** already running in another tab
- [ ] A **backup meeting** already processed, in case the live one fails
- [ ] Browser zoom **100%**, bookmarks bar hidden, other tabs closed
- [ ] Notifications off

---

## 0:00 – 0:21 · Who you are

**DO:** Camera on you. Dashboard visible behind or beside you.

> Hi, I'm Umar. This is Meetly AI — a meeting notetaker.
>
> It records your call, transcribes it, and helps you find the part that mattered.
>
> Fathom was my reference, not my blueprint. The design decisions are mine, and I'll come
> back to those at the end.

---

## 0:21 – 1:15 · Record a real meeting

**DO:** Click **Record**. Pick "The meeting, with everyone in it".

> I'll record a real call right now.

**DO:** Browser asks which tab to share. Pick the Zoom tab. **Point at the "Share tab audio"
checkbox as you tick it.**

> This part matters — I'm sharing the tab audio, not just my microphone.
> So it captures everyone on the call, not only me.

**DO:** Recording starts. Point at the level meter — that is live audio, and it shows
sound is genuinely arriving. Say nothing; let it be visible.

**DO:** Talk for about 15 seconds so there is something to transcribe. Then click
**Mark this moment**.

> And while the call runs, I can mark a moment — so I don't have to remember it happened
> at four minutes twenty.

**DO:** Click **Stop and process**.

> Now it transcribes with Whisper, and summarises.

---

## 1:15 – 1:53 · What comes back

**DO:** The meeting page opens. Let the processing steps run. Scroll the transcript.

> The transcript, timestamped line by line.

**DO:** Open the **Summary** tab.

> The summary, and the action items pulled out of it.

**DO:** Point at the small grey line under the summary.

> And this line says where the summary came from. An AI notetaker that won't tell you which
> of its output is AI is asking for trust it hasn't earned.

**DO:** Open the **Highlights** tab.

> And the moment I marked is already here — on the line being spoken at that second.

---

## 1:53 – 2:33 · The eight-person hour-long call

**DO:** Go to **Meetings**, open **AI Platform Architecture Review**.

> The brief asks about an eight-person call that runs an hour. This is it — eight people,
> fifty-eight minutes.

**DO:** Press play. Let it run 3–4 seconds so the transcript scrolls.

> Playback and transcript are tied together — it follows along on its own.

**DO:** Click a transcript line further down.

> And clicking any line jumps the audio there.

**DO:** Switch the summary template — General → Engineering review.

> Templates re-read the transcript. Not the same summary relabelled — these sections cite
> the exact line they came from.

---

## 2:33 – 3:05 · Search and share

**DO:** Use the top search. Type a phrase you know is in that meeting.

> Search runs across every transcript, summary, action item and highlight.

**DO:** Point at the left rail of meetings with counts — no narration needed.

**DO:** Click a result — it lands on the exact moment.

**DO:** Click **Share clip**, create it, copy the link. **Open it in a private window.**

> And a clip — ffmpeg cuts the real audio out. Private window, not signed in. That's for
> the person who wasn't on the call.

---

## 3:05 – 4:37 · My design decisions

> Now the part I said I'd come back to. Three things I changed, and why.

**DO:** Back to a meeting page. Point at the transcript rail on the right.

> **One.** In Fathom the transcript is a tab, so checking what was actually said means
> leaving the summary.
>
> Here it's a permanent rail. Everything else on this page is derived from the transcript,
> so it shouldn't be something you navigate away from.

**DO:** Go to the **Meetings** list. Point at the time column, then the day headings.

> **Two.** Rows, not cards. Each one starts with the time in a fixed column, under day
> headings that stick while you scroll.
>
> Because that column is fixed, the list lines up on one axis — you can scan it without
> reading it. Cards look more designed and scan worse.

**DO:** Look at the camera for this one.

> **Three** — the one I'd want you to hear.
>
> I first built this page around a speaker timeline. One lane per person, showing who
> dominated and where the room went quiet. It was the most interesting thing I built.
>
> Then I used it. It read as a chart sitting where a player should be — you could see the
> shape of the call, but you couldn't watch it. So I cut it and put the player back.
>
> The timeline was the better artefact. The player is the better product.

---

## 4:37 – 5:00 · What I cut, and close

> Last thing — what I cut. No bot joining the call: tab sharing records the same audio, and
> the brief allows the stub. And no login, because the live link has to open for someone who
> isn't signed in.

**DO:** Look at the camera.

> It's all in the repo, including the agent logs. Thanks.

---

## ❌ Don't

- Don't show code or the repo
- Don't show installation or setup
- Don't tour Calendar or Settings
- Don't list your tech stack out loud — it's in the README
- Don't apologise for anything
- Don't go over 5:00

---

## 🔁 If the live recording fails

Don't restart the video. Say this and move on:

> That didn't process — let me show you one I recorded earlier.

Then open your backup meeting and carry on from **1:10**. Recovering calmly looks better than
a re-take.

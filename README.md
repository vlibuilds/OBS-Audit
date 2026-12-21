# OBS Audit

**[Launch the live demo →](https://vlibuilds.github.io/OBS-Audit/)** · No download or sign-in required.

**Designed and led by [Vincent Li](https://github.com/vlibuilds)** · Operations case study and quality review toolkit

A coordinator calls to move Shuttle 42 from Gate 4 to Gate 7. The operator repeats the new gate, saves it and ends the call. Ninety seconds later, passengers receive an alert telling them to board at Gate 4.

**Where should the audit end?** Listening to the call confirms the readback. Following the case through delivery reveals the missed handoff.

[![A 15-minute fictional case. Gate 4 closes at 09:02. The operator saves Gate 7 at 09:06:10, sends an alert naming Gate 4 at 09:09:30 and corrects it at 09:11:55.](preview.png)](https://vlibuilds.github.io/OBS-Audit/)

[Try the practice case](https://vlibuilds.github.io/OBS-Audit/) · [Use the blank worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html) · [Set up a review](GUIDE.md)

The practice case and worksheet open directly in your browser. They use simulated screens and text, with no device recording or account required.

## What I led

I redesigned a call-based quality audit after seeing how much of an operator’s work happened outside the call. One screen might show a warning before the phone rang. A second could show whether a change reached the next person.

I piloted a dual-screen review using OBS Studio, pairing an operator’s view with a time-matched control view. I developed a scorecard, reviewer instructions and a training example, then worked with operations leadership, IT, quality assurance and training on the first rollout. We kept the familiar review form and added a way to follow a case from the first signal through the last handoff.

One decision mattered especially for coaching. **Insufficient evidence gets its own finding.** Missing audio cannot tell a reviewer whether someone completed a call.

## Try the method in five minutes

1. Open the [practice case](https://vlibuilds.github.io/OBS-Audit/). Follow the call from **09:03 to 09:08**. Which details did the operator confirm?
2. Move to **09:09:30**. Compare the saved board with the delivery receipt. Which view establishes what passengers received?
3. At **09:13:40**, decide whether you can tell if the accessibility desk answered.
4. Rate each check, cite the event that supports your decision and compare it with the reference. Export your report before closing the page.
5. Use the [worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html) to write your own questions and save a reusable template.

<details>
<summary>Check your reasoning against the reference review</summary>

| Finding | Evidence in the fictional case |
| --- | --- |
| Met | The operator confirmed the change at 09:04:20 and saved Gate 7 at 09:06:10. These are two separate checks. |
| Missed | The first delivered alert at 09:09:30 named Gate 4. The correction came 2 minutes and 25 seconds later. |
| Unclear | The desk contact opened, but the audio and line history cannot establish a connection. |
| N/A | The shuttle boarded at Gate 7, so no cancellation notice was due. |

Of five checks, four applied and three had conclusive evidence. Evidence coverage was **3/4 (75%)**. The operator met **2/3** of the conclusive checks. These figures describe the exercise only.

</details>

## Where the tools fit

[OBS YANK](https://github.com/vlibuilds/OBS-YANK) locates a recording by station and time. [VLip](https://github.com/vlibuilds/VLip) finds a phrase or timestamp in a saved file and exports a clip. OBS Audit gives the reviewer a way to document what those moments establish. All three work independently.

The shuttle story and public tools were created for this portfolio. The repository contains no workplace footage, internal forms or staff records. Vincent Li led the project and used ChatGPT and Codex to help implement, document and test the public examples. This independent project has no affiliation with OBS Studio.

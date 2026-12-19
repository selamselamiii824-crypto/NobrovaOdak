## Inspiration

Attention is the resource we spend most and measure least. Notifications, endless feeds and a dozen open tabs make life easier on one hand and cut our stretch of focus to minutes on the other. We read plenty that describes this; nobody told us concretely "how scattered is your attention, which component is weak, and what would fix it".

In neuroscience, attention is not one thing: sustained attention, selective attention and reaction control are studied as separate processes. We wanted a single tool that brings those three together, measures them and turns the result straight into an action plan: **Nobrova**.

## What we learned

- **Measuring is different from feeling.** Users describe their attention as "scattered" or "fine", but the test result often does not match that impression. Once we scored the three components separately, we saw that someone who calls their attention scattered may only struggle with reaction control.
- **Attention is a state, not a trait.** Sleep, environment and motivation move the score directly. So the site never says "this is who you are"; it says "this is your performance right now" and invites you to measure again.
- **Transparency is trust.** We wrote down how scores are calculated, which limits apply and which sources they rest on. A score whose rule you cannot see is a score you do not trust.
- **Speak in rules, not in slogans about AI.** The system calls no external AI service; scores come from fixed, auditable rules and all computation stays in the user's browser. That gave us something defensible before a jury and in real use.

## How we built it

**1. Measurement layer.** We designed three separate tasks: catching a rare target among letters (sustained attention), typing the correct one of two coloured words (selective attention), and tapping on green but stopping on red (reaction control). Each task shows its own rule before it starts, and each works on its own.

**2. Scoring layer.** Sustained attention subtracts the false-alarm rate from the correct-tap rate; selective attention weights accuracy lightly by mean response time; reaction control combines a speed score with success at holding back on red. The three become one 0–100 focus score in three levels: 0–39 scattered, 40–69 fluctuating, 70–100 gathered.

**3. Action layer.** The result screen does more than give a number: it names your strongest and weakest component, orders six training methods by the weak one, and the daily-plan tool places that training into hours (Pomodoro, deep focus or short blocks; morning, afternoon or evening rhythm).

**4. Interface.** We wrote a single-file site with no external libraries. It has dark/light mode, a 14-language selector and a responsive layout. The design puts readability and seriousness ahead of show.

**5. App side.** We built the same logic in Android (Java): a home screen, a cognitive-load test and a neuro-plan screen. The project runs on the same rules on the web and on the phone.

## Challenges we ran into

- **The "AI" expectation against transparency.** The jury wants to see AI; we wanted to show where the score comes from. The answer: build a rule-based, auditable system and say so plainly. A score with a written rule instead of a vague "smart score".
- **Short tests that stay reliable.** Cutting time hurt accuracy. We kept each test between 45 and 60 seconds and adjusted stimulus and trial counts to fit.
- **The measurement breaking itself.** In the first version words did not show, the counter froze and scores came out zero. We rewrote the test engine with each task as its own object and verified them one by one in the browser.
- **Language and theme plumbing.** When some texts moved into the translation dictionary, raw keys appeared on screen; we added the Turkish dictionary as well and checked both languages to fix it.

## What we learned (about the process)

- Making an interface look "professional" is less about decoration and more about **restraint**: smaller headings, thin rules, calm colours, regular spacing.
- What earns a user's trust is not a claim but **drawing a limit**: saying "this is not a medical diagnosis" does not weaken the system, it strengthens it.
- The biggest risk for a small team is growing the scope. One file, one logic, one scoring rule — all three saved us time in the end.

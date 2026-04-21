# Design Rationale: Daily Reflection Tree v2.0

**DT CultureTech BA/DS Fellowship** | Candidate Write-Up

---

## Why These Questions

The hardest part of designing a reflection tool isn't the architecture — it's writing questions that people actually pause on, rather than click through to reach the end.

Every question in this tree was designed against one test: **would a real person hesitate before choosing?** If every option feels flattering, the tool is useless. If every option feels like a trap, people quit. The goal is productive discomfort — the kind that produces insight rather than shame.

### Axis I: Locus of Control

The opening question uses a weather metaphor ("Sunny / Cloudy / Stormy / Foggy") rather than a direct question about control because direct questions are gameable. "Did you feel in control today?" invites a socially desirable answer. "What was the weather?" surfaces the *felt* quality of the day and lets the decision node route accordingly.

The tree then diverges immediately based on whether the day felt positive or difficult:

- **Positive days** ask *what drove good outcomes* — revealing whether the person credits their own preparation/adaptation (internal locus) or luck/others (external locus). A follow-up on whether they *earned* it vs whether it *arrived* probes the same construct from a different angle.
- **Difficult days** ask *first instinct when things got hard* — revealing whether the response was active (look for what's controllable) or passive (wait, freeze). A follow-up on *the story running in the background* surfaces the Rotter-Dweck distinction: fixed narratives ("this keeps happening to me", "I don't have what it takes") versus growth-oriented framing ("I've been here before").

The key branch question — "Was there a choice, even a small one?" — is adapted from Dweck's growth mindset research. The phrase "even a small one" is load-bearing: it lowers the bar enough for people in genuinely constrained circumstances to find agency, without giving high-agency people an easy pass.

### Axis II: Contribution vs Entitlement

Psychological entitlement (Campbell et al., 2004) is invisible to the person experiencing it. An entitled employee doesn't feel entitled — they feel *undervalued*. This makes direct questioning useless ("Were you entitled today?" would never surface anything real).

Instead, the tree works indirectly:

- The opening question asks about *energy beneath the interaction* — forcing the person to consider whether they were giving or receiving.
- For people who report contribution, the next question asks whether they gave *beyond what was required* — the OCB (Organ, 1988) construct. A follow-up for those who *intended* to but didn't probes *what got in the way* — which distinguishes legitimate depletion (a contribution signal) from disengagement (an entitlement signal).
- For people who report entitlement, a critical probe asks *what they were offering while they waited for what they deserved*. The options here are carefully designed: "I kept contributing regardless" routes to a contribution reflection, while "I pulled back" or "I spent energy on the unfairness" routes to an entitlement reflection that names the pattern directly but without shame.

The six reflection nodes in this axis required the most iteration. Early drafts moralised ("you should have contributed more"). Final drafts validate before reframing: "Feeling undervalued is real — and sometimes completely justified... The question isn't whether you deserved more. You may well have."

### Axis III: Radius of Concern

Maslow's 1969 paper on self-transcendence argues that the healthiest form of human motivation is outward-facing — the peak above self-actualization is not personal fulfilment but concern for something beyond the self. Batson's (2011) perspective-taking research operationalises this as the cognitive act of imagining another's experience.

The tree implements this through concentric frames:

- The opening question maps *who was in the employee's awareness* during today's biggest challenge: just themselves, one other, a team, or someone entirely downstream (customer, user).
- Each answer routes to a contextually appropriate follow-up. For self-focused answers: "Were you aware of how it might be landing on others?" For dyad answers: "Were you making your case or understanding theirs?" For team/wide answers: "How vivid were the people your work ultimately serves?"
- A catch-all probe at the end asks whether there's *one person your work touched today whose experience you didn't consider* — this is designed to create a sudden widening of perspective in the reflection moment, even for self-focused days. Answering "yes, and now I'm wondering about them" routes to a reflection that *celebrates the wondering itself* as the practice.

---

## Branching Trade-offs

**Depth vs completion rate.** A richer tree produces more nuanced reflections but risks abandonment. The v2.0 tree averages 7–9 nodes per path (compared to 5–6 in v1.0). Testing would be needed to confirm completion rates, but the axis-bridging keeps transitions feeling conversational rather than interrogative.

**Option distinctiveness.** Every options list was interrogated: would a real person distinguish between B and C? The "first instinct" question on Axis I has "I waited" and "I froze" as separate options because they represent meaningfully different psychological states — passive hope vs genuine paralysis — and deserve different routing.

**Axis cross-awareness.** The tree accumulates signals across axes, and the 8 summary templates are chosen based on the *combination* of all three dominant signals. A person with internal locus + entitlement + altrocentric is a specific psychological profile (high agency, low generosity, high empathy) that deserves a different reflection from someone with external + entitlement + self. The templates address these combinations directly.

---

## Real-World Additions (v2.0 improvements)

1. **Session history panel.** Past reflections are saved to localStorage and displayed in a slide-out panel, showing axis results and mood for each session. This enables trend awareness over time without a backend.

2. **Markdown export.** Users can export their daily reflection as a formatted `.md` file, enabling journaling, manager check-ins, or personal archives.

3. **Deterministic halting-all-paths validation.** Every decision node routes exhaustively — all option strings are explicitly matched. No path can fall through without a defined destination.

4. **Progress bar and axis indicators.** Visual feedback helps users understand where they are in the conversation, reducing mid-session abandonment.

---

## Psychological Sources

- **Rotter, J.B. (1954).** *Social learning and clinical psychology.* — Locus of control as a stable personality variable predicting behaviour outcomes.
- **Dweck, C. (2006).** *Mindset: The New Psychology of Success.* — Growth vs fixed mindset; the belief that abilities develop through effort and strategy.
- **Campbell, W.K., Bonacci, A.M., Shelton, J., Exline, J.J., & Bushman, B.J. (2004).** *Psychological entitlement: Interpersonal consequences and validation of a self-report measure.* Journal of Personality Assessment.
- **Organ, D.W. (1988).** *Organizational citizenship behavior: The good soldier syndrome.* — Discretionary effort beyond formal job requirements.
- **Maslow, A.H. (1969).** *The farther reaches of human nature.* — Self-transcendence as the level above self-actualization in motivated human behaviour.
- **Batson, C.D. (2011).** *Altruism in humans.* — Perspective-taking as a cognitive act of imagining another's experience, distinct from sympathy.

---

## What I'd Still Improve

1. **Cross-axis probing.** A person with internal locus but entitlement orientation is a specific, interesting pattern. Currently the tree treats axes independently after accumulating signals. Future versions could use combined signal state to ask *different* questions on Axis III depending on Axis I + Axis II results.

2. **Streak tracking.** The history panel currently shows individual sessions. With streak data, a user could see: "You've leaned external for 4 consecutive days" — which is actionable in a way that a single snapshot isn't.

3. **Manager-mode aggregation.** If deployed team-wide, anonymised signal data could surface team-level patterns (e.g. a whole team trending toward entitlement after an org change). This is the management operating system use case — the data structure already supports it.

4. **Question rotation.** After 5+ sessions, employees will have memorised options and may answer less honestly. Variant questions testing the same construct should be introduced on rotation to maintain reflection quality.

---

*Nodes: 52 | Questions: 16 | Decisions: 14 | Reflections: 12 | Bridges: 2 | Summary: 1 | Start/End: 2*
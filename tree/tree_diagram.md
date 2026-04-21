# Tree Diagram — Daily Reflection Tree v2.0

```mermaid
flowchart TD
    START([🌙 START]) --> A1_OPEN

    subgraph AXIS1["AXIS I · Locus of Control"]
      A1_OPEN{"Weather report today?"}
      A1_OPEN -->|Sunny / Cloudy| A1_Q_HIGH
      A1_OPEN -->|Stormy / Foggy| A1_Q_LOW
      A1_Q_HIGH{"What drove\ngood outcomes?"} -->|Own skill/adaptation| A1_Q_AGENCY
      A1_Q_HIGH -->|Luck / others| A1_Q_CREDIT
      A1_Q_LOW{"First instinct\nwhen stuck?"} -->|Took control/pushed| A1_Q_AGENCY
      A1_Q_LOW -->|Waited/froze| A1_Q_STUCK
      A1_Q_AGENCY{"Was there a\nchoice to make?"} -->|Yes, consciously/hindsight| A1_R_INT
      A1_Q_AGENCY -->|Maybe/No| A1_R_EXT
      A1_Q_CREDIT{"Did you earn\ngood outcomes?"} -->|Earned/mostly earned| A1_R_INT
      A1_Q_CREDIT -->|Luck/arrived| A1_R_EXT_SOFT
      A1_Q_STUCK{"What story\nwere you telling?"} -->|Victim narratives| A1_R_EXT
      A1_Q_STUCK -->|I've been here before| A1_R_INT_QUIET
    end

    A1_R_INT([✦ REFLECT: Internal\nsignal axis1:internal]) --> B12
    A1_R_INT_QUIET([✦ REFLECT: Quiet internal\nsignal axis1:internal]) --> B12
    A1_R_EXT([✦ REFLECT: External\nsignal axis1:external]) --> B12
    A1_R_EXT_SOFT([✦ REFLECT: Soft external\nsignal axis1:external]) --> B12

    B12[BRIDGE: What you gave] --> A2_OPEN

    subgraph AXIS2["AXIS II · Contribution vs Entitlement"]
      A2_OPEN{"Energy in main\ninteraction?"}
      A2_OPEN -->|Tried to help/create| A2_Q_DEEP
      A2_OPEN -->|Did my part| A2_Q_FLAT
      A2_OPEN -->|Waiting to receive/motions| A2_Q_ENT
      A2_Q_DEEP{"Did you give\nbeyond your role?"} -->|Yes, gladly or unnoticed| A2_R_CONT_STRONG
      A2_Q_DEEP -->|Intended/depleted| A2_Q_BARRIER
      A2_Q_FLAT{"Choice or\nceiling?"} --> A2_R_CONT_FLAT
      A2_Q_ENT{"What felt\nundeserved?"} -->|Recognition/fairness| A2_Q_ENT_PROBE
      A2_Q_ENT -->|Direction/vague| A2_R_ENT
      A2_Q_BARRIER{"What stopped\nyou giving more?"} -->|Depleted/unsafe| A2_R_CONT_TIRED
      A2_Q_BARRIER -->|Invisible/self-absorbed| A2_R_ENT_MILD
      A2_Q_ENT_PROBE{"Still contributing\nwhile waiting?"} -->|Yes, kept going| A2_R_CONT_STRONG
      A2_Q_ENT_PROBE -->|Pulled back / disengaged| A2_R_ENT_AWARE
    end

    A2_R_CONT_STRONG([✦ REFLECT: Strong contribution]) --> B23
    A2_R_CONT_FLAT([✦ REFLECT: Flat contribution]) --> B23
    A2_R_CONT_TIRED([✦ REFLECT: Tired, depleted]) --> B23
    A2_R_ENT_MILD([✦ REFLECT: Mild entitlement]) --> B23
    A2_R_ENT([✦ REFLECT: Entitlement]) --> B23
    A2_R_ENT_AWARE([✦ REFLECT: Entitlement — aware]) --> B23

    B23[BRIDGE: Who you thought about] --> A3_OPEN

    subgraph AXIS3["AXIS III · Radius of Concern"]
      A3_OPEN{"Whose experience\nwere you aware of?"}
      A3_OPEN -->|Mine only| A3_Q_SELF
      A3_OPEN -->|Me + one other| A3_Q_DYAD
      A3_OPEN -->|Team / customer| A3_Q_WIDE
      A3_Q_SELF{"Tunnel vision\nor awareness?"} -->|In my head/self-focused| A3_Q_PROBE
      A3_Q_SELF -->|Noticed others/their impact first| A3_R_ALTRO
      A3_Q_DYAD{"Making your case\nor understanding theirs?"} -->|My case/survival mode| A3_Q_PROBE
      A3_Q_DYAD -->|Understanding/tracking both| A3_R_ALTRO
      A3_Q_WIDE{"How vivid was the\nperson you serve?"} -->|Very/somewhat vivid| A3_R_ALTRO
      A3_Q_WIDE -->|Abstract/not present| A3_Q_PROBE
      A3_Q_PROBE{"Person you didn't\nconsider today?"} -->|Yes, wondering now| A3_R_SELF_AWARE
      A3_Q_PROBE -->|Can't picture/unsure| A3_R_SELF
      A3_Q_PROBE -->|Had good read on others| A3_R_ALTRO_Q
    end

    A3_R_SELF([✦ REFLECT: Self-centric]) --> SUMMARY
    A3_R_SELF_AWARE([✦ REFLECT: Self, but aware]) --> SUMMARY
    A3_R_ALTRO_Q([✦ REFLECT: Quiet altrocentric]) --> SUMMARY
    A3_R_ALTRO([✦ REFLECT: Altrocentric]) --> SUMMARY

    SUMMARY["📊 SUMMARY\n8 templates × 3 axes\n+ export to Markdown\n+ saved to history"]
    SUMMARY --> END([✓ END])
```

## Unique path count
- Axis I: 4 reflection outcomes × 2 question sub-paths = **6 routes**
- Axis II: 6 reflection outcomes via 5 question sub-paths = **8 routes**
- Axis III: 4 reflection outcomes via 3 question sub-paths = **7 routes**
- **Summary templates: 8** (2³ dominant signal combinations)

Total distinct conversation experiences: **32+**
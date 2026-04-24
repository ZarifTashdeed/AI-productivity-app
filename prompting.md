# TLDR Prompt Engineering Documentation

## Overview

TLDR uses a multi-prompt orchestration strategy with Amazon Bedrock's Claude 3 Sonnet model to transform unstructured video transcripts into structured, actionable learning outputs. This document explains the design philosophy, prompt structure, and model selection rationale.

---

## Model Selection: Why Claude 3 Sonnet?

- **Capability** — Strong instruction-following for structured outputs without hallucination
- **Speed** — Fast enough for real-time app responses (critical for PartyRock UX)
- **Cost** — Sonnet offers best price-to-performance for bulk summarization work
- **Reliability** — Consistent JSON parsing and format adherence

**Trade-off Considered:** Opus has higher quality but slower; Haiku is cheaper but weaker on structured output generation. Sonnet struck the balance for a productivity app.

---

## Prompt Architecture

TLDR uses **five sequential prompts**, each optimized for a specific output type:

### 1. **Summary Generation Prompt**

```
Task: Create a concise, 50-100 word summary of the video content.

Input: 
- Video Title: {title}
- User Goal: {user_goal}
- Transcript: {transcript}

Requirements:
- Use simple, active language
- Focus on the core idea(s) that align with the user's stated goal
- Avoid jargon; explain technical concepts in layman's terms
- Include the "so what" — why this matters

Output: A single paragraph summary
```

**Design Rationale:**
- User goal acts as a **filter** — focuses summary on relevant content, not everything
- Length constraint prevents rambling; forces clarity
- "So what" requirement ensures relevance, not just information

---

### 2. **Key Takeaways Prompt**

```
Task: Extract 4-6 key takeaways from the video.

Input:
- Video Title: {title}
- User Goal: {user_goal}
- Transcript: {transcript}

Requirements:
- Each takeaway must be a complete, standalone idea (not fragments)
- Frame in statement form: "[Concept]: [Explanation]"
- Rank by relevance to the user goal (most relevant first)
- Include a brief rationale for why each matters
- Each takeaway should be actionable or memorable

Output: Numbered list of 4-6 takeaways
```

**Design Rationale:**
- Statement form (not fragments) forces completeness and clarity
- Ranking ensures user sees most relevant insights first
- "Why it matters" bridge helps learners connect content to goals
- 4-6 range avoids both information overload and under-summarization

---

### 3. **Personal CTAs (Call-To-Action) Prompt**

```
Task: Generate 4-5 specific, personal action steps based on the video content.

Input:
- Video Title: {title}
- User Goal: {user_goal}
- Key Takeaways: {takeaways}
- Transcript: {transcript}

Requirements:
- Each CTA must be testable/measurable within 7 days
- Start with a verb (Audit, Design, Protect, Eliminate, etc.)
- Include a specific detail or example (not abstract)
- Prioritize by impact (highest impact first)
- Frame as "you" language (personal responsibility)
- Avoid generic advice; make it specific to the content

Output: Numbered list of 4-5 CTAs with brief explanations
```

**Design Rationale:**
- 7-day window = realistic for busy professionals to test
- Verb-first structure = clarity + accountability
- Specific examples prevent vague advice ("be better")
- Impact ranking = users can prioritize
- "You" language = ownership (not passive learning)

---

### 4. **Visual Learning Map Prompt**

```
Task: Create an ASCII flow diagram that visualizes the core concepts and how they connect.

Input:
- Video Title: {title}
- Key Takeaways: {takeaways}
- Main Argument: {main_thesis_from_transcript}

Requirements:
- Structure as Problem → Root Cause(s) → Solution → Outcome
- Use ASCII art (arrows, brackets, hierarchy) — must be readable in plain text
- Maximum 12 lines; prioritize clarity over detail
- Show causal relationships (use → or ├─ for connections)
- Include 2-3 sub-points under each major section

Output: ASCII diagram with 3-5 major branches
```

**Design Rationale:**
- Visual structure aids memory and comprehension (proven by cognitive science)
- ASCII format = portable, works everywhere (no image dependencies)
- Problem→Solution arc = mirrors how learning sticks (emotional/narrative structure)
- Forced brevity = must eliminate noise

---

### 5. **SMART Checklist Prompt**

```
Task: Generate a SMART-based actionable checklist (5 items, one per SMART letter).

Input:
- User Goal: {user_goal}
- Personal CTAs: {ctas}
- Key Takeaways: {takeaways}

Requirements:
- Each item must directly map to SMART criteria (Specific, Measurable, Achievable, Relevant, Time-bound)
- Frame as actionable checkboxes, not theory
- Items should span the next 1-2 weeks
- Include 2-3 follow-up actions at the end
- Make it clear what "done" looks like for each item

Output: 5-item checklist + 3-item follow-up action list
```

**Design Rationale:**
- SMART framework = proven model for goal-setting (familiar to professionals)
- Checkbox format = dopamine reward (psychological boost)
- Time-bound elements = prevents indefinite procrastination
- Follow-ups = extend engagement beyond initial learning

---

## Prompt Engineering Iterations & Learnings

### Iteration 1: Single Long Prompt
**Problem:** Model tried to do everything in one response; outputs were jumbled and priorities unclear.  
**Solution:** Split into five focused prompts, each with clear success criteria.

### Iteration 2: Missing Context Passing
**Problem:** Later prompts (CTAs, SMART checklist) lost connection to earlier outputs; generated generic advice.  
**Solution:** Pass previous outputs (summary, takeaways) as context to downstream prompts for consistency.

### Iteration 3: Vague Output Formats
**Problem:** Model sometimes returned prose when lists were requested, or vice versa.  
**Solution:** Added explicit format instructions ("Numbered list," "ASCII diagram," "Checkboxes").

### Iteration 4: Over-Generalization
**Problem:** Takeaways and CTAs were too universal; didn't reflect the user's stated goal.  
**Solution:** Made user_goal a **required parameter** in every prompt; used it as a filtering mechanism.

### Iteration 5: Actionability Gap
**Problem:** CTAs sounded good but were too vague to actually implement (e.g., "improve your routine").  
**Solution:** Added "specific detail or example" requirement and forced verb-first structure.

---

## Input Requirements & Constraints

### What TLDR Needs
1. **Video Title/Topic** (string, < 100 chars) — used for context and output framing
2. **Transcript/Notes** (text, 500–5000 words) — sweet spot for quality output
3. **User Goal** (string, 1-2 sentences) — critical for filtering relevance

### Known Limitations
- **Transcripts < 500 words** → outputs may be thin; model doesn't have enough content to work with
- **Highly technical content** (deep math, code-heavy) → TLDR generalizes; best for conceptual/business content
- **Non-English transcripts** → works but with lower quality; model was trained primarily on English
- **Unstructured rambling** → model does well with messy input, but outputs are more fragmented

---

## Quality Assurance & Testing

### How to Validate TLDR Output Quality

1. **Summary Check:** Would someone unfamiliar with the video understand the core idea?
2. **Takeaways Check:** Are they specific to this video or generic life advice?
3. **CTA Check:** Could you actually do these in the next 7 days?
4. **Map Check:** Does it show cause-and-effect, not just a list?
5. **Checklist Check:** Are the success criteria clear ("done" is unambiguous)?

### Example Test Case
**Input:** Productivity video transcript (2000 words)  
**Quality Pass Criteria:**
- ✓ Summary < 100 words and includes "why it matters"
- ✓ Takeaways are specific to the video (not generic)
- ✓ CTAs include specific examples (e.g., "remove one app" not "reduce distractions")
- ✓ Visual map shows problem → solution arrow
- ✓ SMART checklist has at least one time-bound element (e.g., "by Friday")

---

## Future Prompt Improvements

1. **Multi-Modal Input** — Accept YouTube URLs directly via YouTube Transcript API; remove manual paste requirement
2. **Output Style Selection** — Let users choose "visual learner," "kinesthetic," or "analytical" variants of outputs
3. **Deeper Context Modeling** — Pass industry/role context to make CTAs more relevant (e.g., CTAs for "software engineer" vs "business manager")
4. **Feedback Loop** — Track which outputs users actually implement; use signals to refine prompt weights
5. **Chaining with Reflection** — Add a "what worked?" prompt after 1 week to close the feedback loop

---

## Model & Cost Transparency

**Current Setup:**
- Model: Claude 3 Sonnet (via Bedrock)
- Estimated cost per run: ~$0.02–0.04 (varies by transcript length)
- Latency: 3–8 seconds per complete run (5 prompts in series)

**Cost Breakdown (approximate):**
- Summary: $0.005
- Takeaways: $0.008
- CTAs: $0.008
- Learning Map: $0.005
- SMART Checklist: $0.006

---

## Debugging & Troubleshooting

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| Generic takeaways | User goal not specific enough | Ask user to clarify goal (e.g., "skill I want to learn") |
| Takeaways don't match transcript | Transcript too long (>5000 words) | Suggest user trim to most relevant section |
| CTAs are vague | Prompt context lost | Ensure takeaways are passed to CTA prompt |
| Visual map is a list, not a diagram | Model doesn't understand ASCII structure | Add example ASCII diagram to prompt |
| SMART items aren't time-bound | Prompt missing urgency context | Add "user has 7 days" explicit constraint |

---

## Resources & References

- **Prompt Engineering Guide:** [Anthropic's Prompt Engineering Documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- **Bedrock Model Docs:** [AWS Bedrock Claude Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids-supported.html)
- **Learning Science:** *Make It Stick* (Brown, Roediger, McDaniel) — informed CTA and checklist design
- **SMART Framework:** https://en.wikipedia.org/wiki/SMART_criteria

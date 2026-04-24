# TLDR Architecture & Data Flow

## System Architecture Diagram

```mermaid
graph TD
    A["📥 User Inputs"] --> B["PartyRock Interface"]
    
    A1["Video Title"] --> A
    A2["Transcript/Notes"] --> A
    A3["User Goal"] --> A
    
    B --> C["Amazon Bedrock"]
    
    C --> D1["Prompt 1: Summary"]
    C --> D2["Prompt 2: Key Takeaways"]
    C --> D3["Prompt 3: Personal CTAs"]
    C --> D4["Prompt 4: Visual Map"]
    C --> D5["Prompt 5: SMART Checklist"]
    
    D1 --> E["Claude 3 Sonnet Model"]
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    
    E --> F1["Summary Output"]
    E --> F2["Takeaways Output"]
    E --> F3["CTA Output"]
    E --> F4["Map Output"]
    E --> F5["Checklist Output"]
    
    F1 --> G["📤 Aggregated Results"]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G
    
    G --> H1["Display in UI"]
    G --> H2["Copy & Paste"]
    G --> H3["Share/Export"]
```

---

## Data Flow: Step-by-Step

### Phase 1: Input Collection
```
User fills three form fields:
├─ Video Title (semantic context)
├─ Transcript (raw content to analyze)
└─ User Goal (relevance filter)
```

### Phase 2: Prompt Orchestration
Each prompt is sent sequentially to Bedrock with full context:

**Prompt 1** → Summary  
↓ (Context passed forward)  
**Prompt 2** → Key Takeaways  
↓ (Context passed forward)  
**Prompt 3** → Personal CTAs  
↓ (Context passed forward)  
**Prompt 4** → Visual Learning Map  
↓ (Context passed forward)  
**Prompt 5** → SMART Checklist  

### Phase 3: Output Generation
Each prompt returns structured text → PartyRock formats → displayed to user

---

## Component Breakdown

### Input Layer
| Component | Role | Example |
|-----------|------|---------|
| **Video Title** | Semantic anchor for all outputs | "The Psychology of Productivity" |
| **Transcript** | Raw content to be analyzed | Full 2000-word transcript |
| **User Goal** | Relevance filter; personalizes outputs | "Learn to maintain focus for 4-hour work blocks" |

### Processing Layer (AWS Bedrock)
| Component | Role | Key Model |
|-----------|------|-----------|
| **Summary Generation** | Condense content to 50–100 words | Claude 3 Sonnet |
| **Takeaway Extraction** | Identify 4–6 core ideas | Claude 3 Sonnet |
| **CTA Generation** | Create 4–5 actionable steps | Claude 3 Sonnet |
| **Visual Map Creation** | Generate ASCII flowchart | Claude 3 Sonnet |
| **Checklist Building** | Structure SMART framework | Claude 3 Sonnet |

### Output Layer
| Component | Format | Use Case |
|-----------|--------|----------|
| **Summary** | Prose (1 paragraph) | Quick reference; sharing |
| **Takeaways** | Bullet list (4–6 items) | Memory anchor; discussion |
| **CTAs** | Numbered list (4–5 items) | Implementation roadmap |
| **Visual Map** | ASCII diagram | Visual learning; recall |
| **SMART Checklist** | Checkbox list (5+2 items) | Task management integration |

---

## Information Flow Diagram

```
┌─────────────────────────────────────────┐
│      USER PROVIDES INPUTS               │
│  • Video Title                          │
│  • Transcript (500–5000 words)          │
│  • User Goal                            │
└──────────────┬──────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────────────────────┐
│           AMAZON BEDROCK (Claude 3 Sonnet)                   │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  Input Context: {title, transcript, goal}                    │
│                                                               │
│  ┌─────────────────────────────────────────────────┐         │
│  │ PROMPT 1: Summarize Content                     │         │
│  │ Output: Summary (1 paragraph, 50–100 words)    │         │
│  └─────────────────────────────────────────────────┘         │
│                      ↓                                        │
│  ┌─────────────────────────────────────────────────┐         │
│  │ PROMPT 2: Extract Takeaways                     │         │
│  │ Input: Title + Transcript + Goal + Summary ↑   │         │
│  │ Output: Takeaways (4–6 bullet points)          │         │
│  └─────────────────────────────────────────────────┘         │
│                      ↓                                        │
│  ┌─────────────────────────────────────────────────┐         │
│  │ PROMPT 3: Generate Personal CTAs                │         │
│  │ Input: All previous outputs ↑                  │         │
│  │ Output: CTAs (4–5 actionable steps)            │         │
│  └─────────────────────────────────────────────────┘         │
│                      ↓                                        │
│  ┌─────────────────────────────────────────────────┐         │
│  │ PROMPT 4: Create Visual Learning Map            │         │
│  │ Input: Takeaways + Title ↑                     │         │
│  │ Output: ASCII Flowchart                        │         │
│  └─────────────────────────────────────────────────┘         │
│                      ↓                                        │
│  ┌─────────────────────────────────────────────────┐         │
│  │ PROMPT 5: Build SMART Checklist                 │         │
│  │ Input: Goal + CTAs + Takeaways ↑               │         │
│  │ Output: SMART Checklist (5 items + follow-ups) │         │
│  └─────────────────────────────────────────────────┘         │
│                      ↓                                        │
└──────────────┬───────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      OUTPUTS AGGREGATED                 │
│  ✓ Summary                              │
│  ✓ Key Takeaways                        │
│  ✓ Personal CTAs                        │
│  ✓ Visual Learning Map                  │
│  ✓ SMART Checklist                      │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      USER SEES RESULTS IN UI            │
│  • Reviews all 5 outputs                │
│  • Copies to task manager               │
│  • Starts implementing CTAs              │
└─────────────────────────────────────────┘
```

---

## Technical Stack

| Layer | Technology | Role |
|-------|-----------|------|
| **Frontend** | PartyRock (AWS) | Web UI, input collection, output display |
| **Processing Engine** | Amazon Bedrock | LLM orchestration |
| **Foundation Model** | Claude 3 Sonnet | Text generation (summarization, extraction, ideation) |
| **Prompt Strategy** | Custom engineered prompts | 5 sequential prompts with context passing |

---

## Processing Flow: Latency & Performance

```
Input Submission
        ↓
    ~1s (API call overhead)
        ↓
Prompt 1: Summary Generation
        ↓
    ~1–2s (model processing)
        ↓
Prompt 2: Takeaway Extraction
        ↓
    ~1–2s
        ↓
Prompt 3: CTA Generation
        ↓
    ~1–2s
        ↓
Prompt 4: Visual Map Creation
        ↓
    ~1s (shorter output)
        ↓
Prompt 5: Checklist Building
        ↓
    ~1s
        ↓
Results Aggregated & Displayed
        ↓
    ≈ 5–8 seconds total latency
        ↓
User sees outputs
```

---

## Context Passing Strategy

TLDR uses a "context chain" pattern to maintain coherence:

```
Run 1: Generate Summary
├─ Input: {title, transcript, goal}
└─ Output: summary_text

Run 2: Extract Takeaways
├─ Input: {title, transcript, goal, summary_text} ← Previous output passed in
└─ Output: takeaways_list

Run 3: Generate CTAs
├─ Input: {title, transcript, goal, summary_text, takeaways_list}
└─ Output: ctas_list

Run 4: Create Visual Map
├─ Input: {title, takeaways_list, main_argument}
└─ Output: ascii_diagram

Run 5: Build Checklist
├─ Input: {goal, ctas_list, takeaways_list}
└─ Output: smart_checklist
```

**Benefit:** Each prompt "knows" about previous outputs → consistent, coherent results across all 5 sections.

---

## Error Handling & Constraints

```
Input Validation
├─ Transcript length: 500–5000 words (optimal)
├─ Title: Required, < 100 characters
└─ Goal: Required, 1–2 sentences

Processing Constraints
├─ Model: Claude 3 Sonnet (not Opus, not Haiku)
├─ Timeout: 30 seconds per run
├─ Max retries: 1 (fail-fast design)
└─ Rate limit: 100 requests/minute (PartyRock default)

Output Validation
├─ Summary: 50–100 words (checked)
├─ Takeaways: 4–6 items (checked)
├─ CTAs: 4–5 items (checked)
├─ Map: ASCII format (checked)
└─ Checklist: 5 SMART items (checked)
```

---

## Scalability & Future Architecture

### Current (MVP)
- Single-user, single-request PartyRock app
- Stateless; no database
- ~$0.02–0.04 per run (Bedrock cost only)

### Future (v2: Scalable)
```
┌──────────────────┐
│   Web Frontend   │  (React/Next.js)
└────────┬─────────┘
         │
┌────────▼──────────────┐
│   API Gateway        │  (AWS API Gateway)
└────────┬──────────────┘
         │
┌────────▼──────────────┐
│   Lambda Function    │  (Orchestration + Bedrock calls)
└────────┬──────────────┘
         │
┌────────▼──────────────────┐
│   Amazon Bedrock         │
│   (Claude 3 Sonnet)      │
└──────────────────────────┘
         │
    ┌────┴────────┐
    │             │
 ┌──▼──┐     ┌──▼──┐
 │ DB  │     │ Cache│
```

Benefits:
- Persistent storage (save results, user history)
- Batch processing (bulk video analysis)
- Analytics (which outputs users actually implement)
- Cost optimization (caching frequent patterns)

---

## Security & Privacy

- **No data retention:** PartyRock runs are not logged; transcripts are not stored
- **HTTPS only:** All data in transit is encrypted
- **User responsibility:** Users should not paste proprietary/confidential content

---

## References

- **Prompt Engineering:** See `/docs/prompting.md`
- **Example Outputs:** See `/examples/`
- **Quick Start:** See `/QUICKSTART.md`

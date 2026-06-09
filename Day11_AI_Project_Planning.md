Here is the complete **Day 11** of the 30-Day Course: *AI in Construction*, beginning Module 3 (AI for Project Management) with a focus on AI in project planning.

---

# Day 11: AI in Project Planning

## Day Information

| Item | Details |
|------|---------|
| **Day Number** | 11 |
| **Module Title** | Module 3: AI for Project Management |
| **Learning Objectives** | 1. Understand how AI can assist with work breakdown structure (WBS) creation and activity sequencing.<br>2. Use generative AI to draft a project plan from high‑level inputs (scope, milestones, constraints).<br>3. Apply AI to identify missing activities, dependencies, and potential planning gaps.<br>4. Recognize the difference between AI‑assisted planning and critical path method (CPM) software. |
| **Estimated Study Time** | 2.5 hours |
| **Difficulty Level** | Intermediate (moving beyond beginner) |

---

## Lesson Content

### 1. Concept Overview

**AI in Project Planning: What It Can and Cannot Do**

Project planning in construction includes: defining scope, creating WBS, sequencing activities, estimating durations, assigning resources, and setting milestones. Traditional tools (Primavera P6, Microsoft Project) rely on manual input. **AI can accelerate and improve** the *drafting, validation, and gap analysis* phases.

| Planning Task | AI Capability | Traditional Method |
|---------------|---------------|--------------------|
| Draft WBS from scope statement | Generate a hierarchical task list with industry‑standard naming | Brainstorming + templates |
| Identify missing activities | Suggest activities typically forgotten (mobilization, testing, punch list) | Experience / checklists |
| Sequence activities | Propose logical dependencies (finish‑to‑start, etc.) based on common construction logic | Manual linking |
| Estimate durations (rough) | Provide range estimates based on historical norms (e.g., “typical floor cycle: 5–7 days”) | Expert judgment or historical data |
| Risk identification | Flag activities prone to delay (weather‑dependent, long lead procurement) | Brainstorming |

**Limitations to Keep in Mind:**
- AI does not replace CPM calculations (critical path, float, resource leveling). Use P6 or MS Project for that.
- AI cannot know your specific crew productivity, site constraints, or supplier lead times unless you provide them.
- AI suggestions are **probabilistic**, not deterministic – always validate.

**Key Concepts for Today**

- **WBS (Work Breakdown Structure):** Hierarchical decomposition of project work. AI can generate a draft from a project description.
- **Activity dependencies:** Finish‑to‑Start (FS), Start‑to‑Start (SS), Finish‑to‑Finish (FF), Start‑to‑Finish (SF). AI can propose logical defaults.
- **Planning horizon:** AI is best for near‑term detailed planning (2–6 weeks) and high‑level master planning (entire project). Medium‑term (3–6 months) requires human calibration.

### 2. Industry Applications

**How AI Planning Applies Across Sectors**

| Sector | AI Planning Input | AI Output Example |
|--------|-------------------|--------------------|
| **Buildings** | “12‑story residential tower, concrete structure, one floor per week” | Draft WBS: site prep → foundations → ground floor → typical floor (repeat 11x) → roof → MEP → finishes → punch |
| **Infrastructure** | “5 km highway widening, two lanes each direction, 18 months” | Suggested phases: clearing & grubbing → earthwork → drainage → base course → paving → signage & striping |
| **Roads** | “Roundabout construction at intersection of Main and Oak” | Missing activities identified: traffic signal relocation, temporary lighting, pedestrian detours |
| **Bridges** | “Replacement of single‑span girder bridge over creek” | Dependency suggestion: “Pier construction must finish before girder erection (FS)” |
| **Water Systems** | “1,200 ft of 24″ force main, open cut, three creek crossings” | Risk flag: “Creek crossings – permit acquisition and dewatering likely on critical path” |
| **Industrial Facilities** | “New compressor building adjacent to operating refinery” | Planning gap: “Isolate utilities before demolition – activity not listed” |

### 3. Practical Examples

**Scenario A (AI‑Generated WBS from Project Description):**  
A project manager types into ChatGPT: *“Create a WBS for a 20,000 SF medical office building slab‑on‑grade, steel frame, 8 months schedule. Use level 1 and level 2 only.”*  
AI returns a structured WBS:
- 1.0 Site Work (clearing, utilities, grading)
- 2.0 Foundations (footings, slab, under slab MEP)
- 3.0 Structural Steel (erection, decking, studs)
- 4.0 Enclosure (curtain wall, roofing, insulation)
- 5.0 Interiors (drywall, finishes, cabinetry)
- 6.0 MEP (rough‑in, trim, testing)
- 7.0 External Works (sidewalks, landscaping, signage)
- 8.0 Closeout (punch, training, warranty)

The PM edits, adds site‑specific activities (e.g., “medical gas rough‑in”) and imports into P6.

**Scenario B (Missing Activity Detection):**  
An engineer lists planned activities for a bridge deck pour: formwork, rebar, concrete placement, curing.  
Asks AI: *“What common activities might be missing from a bridge deck pour plan?”*  
AI suggests: falsework inspection, concrete pump setup, vibration plan, test cylinder sampling, finishing, saw cutting joints, membrane curing application, formwork removal.  
The engineer adds three missing items, preventing rework.

**Scenario C (Dependency Logic Validation):**  
A scheduler creates a logic link: “Install windows (SS with exterior insulation).”  
Asks AI: *“Is this dependency correct? If not, suggest alternative.”*  
AI explains: “Exterior insulation typically requires windows installed first to flash and seal properly. Suggest FS (window finish → insulation start) or at least FS‑lag.”  
Scheduler corrects the logic.

### 4. Case Study (Simulated)

> **Case Study: AI‑Assisted Planning for a Hospital Expansion**
>
> **Context:** A GC won a $120M vertical expansion of an existing hospital (live facility). The planning team had 10 days to produce a baseline schedule for the owner. The team was experienced but under pressure.
>
> **Approach using AI:**
> 1. **WBS generation:** Project engineer pasted the owner’s scope narrative into Claude with prompt: *“Create a level‑3 WBS suitable for a hospital expansion with infection control requirements. Include infection control barriers, phased occupancy, and life safety system shutdowns.”* AI produced a 60‑activity WBS in 2 minutes.
> 2. **Gap analysis:** Team compared AI WBS to their manual draft. AI had added “environmental air monitoring” and “daily cleaning of construction‑adjacent patient areas” – both critical but initially missed.
> 3. **Sequencing suggestions:** AI recommended “Lead‑time for MRI shielding procurement should start 6 months before installation” – team added a long‑lead activity.
> 4. **Risk identification:** Prompt: *“Identify high‑risk activities in this WBS for a live hospital.”* AI flagged: hot work near oxygen lines, vibration sensitive equipment, weekend noise restrictions. These were added to risk register.
>
> **Results:**
> - Baseline schedule completed 3 days ahead of internal deadline.
> - Owner complimented the thoroughness of planning, especially infection control integration.
> - Three potential change orders were avoided because activities were included from the start.
>
> **Lesson:** AI is excellent at **cross‑checking** human plans – not replacing them. The best results come from human + AI iteration.

### 5. AI Tool Demonstrations

#### Tool 1: ChatGPT / Claude (WBS and Activity Generation)

| Aspect | Details |
|--------|---------|
| **Purpose** | Draft hierarchical task lists from natural language scope descriptions |
| **Key Features** | Can output as markdown outline, numbered list, or even CSV format |
| **Construction Application** | “Generate a WBS for a 10‑story parking garage precast concrete structure. Level 1 through Level 3.” |
| **Advantages** | Fast, no software required, free |
| **Limitations** | No critical path calculation; output is text, not a schedule file |

#### Tool 2: Microsoft Project (with Copilot)

| Aspect | Details |
|--------|---------|
| **Purpose** | Traditional scheduling software with AI assistance (Copilot in Project) |
| **Key Features** | Copilot can suggest tasks, durations, dependencies based on project description |
| **Construction Application** | Describe “industrial warehouse with tilt‑up panels” → Copilot generates initial task list and basic logic |
| **Advantages** | Integrates with native scheduling engine; outputs .mpp file |
| **Limitations** | Requires Project + Copilot license; still requires significant human editing |

#### Tool 3: Autodesk Build / Procore (AI‑assisted planning features)

| Aspect | Details |
|--------|---------|
| **Purpose** | Construction management platforms with basic AI planning aids |
| **Features** | Autodesk Build: AI suggests predecessors based on similar past projects. Procore: “Schedule Assistant” flags missing activities. |
| **Construction Application** | When creating a new schedule, AI prompts: “You have not included concrete curing time – add 7 days?” |
| **Advantages** | Context‑aware within your project data |
| **Limitations** | Only available in premium tiers; limited to platform’s data model |

---

## Hands-On Activity (25 minutes)

**Title:** *Generate and Critique an AI‑Generated Project Plan*

**Instructions (use any LLM – ChatGPT, Claude, Gemini):**

1. **Prompt the AI** with the following project description:

> *“Create a high‑level project plan (WBS level 2) for a small pedestrian bridge: 80 ft span, prefabricated steel truss, concrete abutments, on a trail in a public park. Include all phases from mobilization to closeout. Assume 6‑month schedule. Output as a numbered outline.”*

2. **Review the output** and identify:
   - Any missing activities (e.g., environmental permitting? park user detours? native plant restoration?)
   - Any illogical sequences
   - Any activities that seem over‑ or under‑scoped

3. **Ask a follow‑up prompt** to the same AI: *“Based on your plan, what are three activities that are often forgotten on a park bridge project?”*

4. **Compare** the AI’s two answers. Did the follow‑up catch something missing from the first?

5. **Write a short summary** (2‑3 sentences) of what the AI did well and where you would add your own expertise.

**Deliverable:** The two AI outputs + your critique summary.

---

## Daily Assignment

| Element | Details |
|---------|---------|
| **Objective** | Use AI to plan a construction phase of moderate complexity and produce a WBS and activity list ready for scheduling software. |
| **Instructions** | 1. Choose a real or hypothetical construction scope (e.g., “install 200 linear feet of 36″ RCP storm drain at 12 ft depth”, “renovate a 2,000 SF office floor”, “build a retaining wall 150 ft long, 10 ft high”).<br>2. Use an LLM to generate a detailed WBS (level 3) and activity list. Prompt must include: scope, constraints (weather, access, working hours), and output format (e.g., table with activity name, duration estimate, predecessors).<br>3. Review the AI output. Add at least 2 activities the AI missed and remove or correct any unrealistic activities.<br>4. Submit: (a) your prompt, (b) raw AI output, (c) your edited version, (d) a one‑paragraph reflection on AI’s planning strengths/weaknesses. |
| **Deliverable** | “AI‑Assisted Project Plan for [Scope]” – 2 pages max |
| **Evaluation Criteria** | (1) Realistic scope, (2) Good prompt engineering, (3) Meaningful human corrections, (4) Insightful reflection |

---

## Daily Quiz (10 Multiple Choice Questions)

**1.** When using AI for project planning, what is the most appropriate role for the AI?  
A) Fully autonomous schedule creation without human review  
B) Drafting WBS, identifying gaps, suggesting dependencies – with human validation  
C) Replacing Primavera P6 entirely  
D) Generating final as‑built schedules  

**2.** Which of the following is an example of a missing activity that AI might identify in a concrete foundation plan?  
A) Pouring concrete  
B) Concrete curing time (if omitted)  
C) Setting up the office trailer  
D) Ordering safety vests  

**3.** In the hospital expansion case study, what was a critical activity that AI added to the WBS that humans initially missed?  
A) Concrete testing  
B) Environmental air monitoring and infection control barriers  
C) Lunch breaks  
D) Owner walkthrough  

**4.** An AI suggests that “crane erection” should precede “lifting steel.” This is an example of:  
A) Resource leveling  
B) A finish‑to‑start dependency suggestion  
C) A cost estimate  
D) A safety violation  

**5.** Which statement about AI and critical path method (CPM) is correct?  
A) AI can calculate critical path and float without scheduling software  
B) AI can propose activities and logic, but critical path calculation still requires CPM software (P6, MS Project)  
C) AI eliminates the need for CPM  
D) AI cannot be used for planning at all  

**6.** A scheduler asks AI: “What activities are commonly forgotten on a road paving project?” The AI returns: “manhole adjustments, tack coat application, compaction testing.” This is an example of:  
A) Gap analysis / missing activity detection  
B) Critical path calculation  
C) Resource assignment  
D) Earned value management  

**7.** When using AI to estimate durations, the output should be treated as:  
A) Contractually binding  
B) A rough range or typical value, requiring validation with project‑specific data  
C) Always accurate to the hour  
D) Irrelevant  

**8.** Which AI tool can generate a WBS as a numbered outline but cannot perform critical path calculations?  
A) ChatGPT / Claude  
B) Primavera P6  
C) Microsoft Project with Copilot  
D) Autodesk Build (scheduling module)  

**9.** In the hands‑on activity, you were asked to follow up with “What are three activities often forgotten?” This technique is useful because:  
A) AI will always repeat the same answer  
B) AI can leverage its training on similar projects to suggest items the user may not have considered  
C) It forces the AI to apologize  
D) It creates a conflict  

**10.** True or false: AI‑generated activity dependencies (e.g., FS links) should be accepted without review.  
A) True – AI has perfect logic  
B) False – AI may suggest incorrect logic (e.g., SS when FS is needed); always review  
C) True – but only for small projects  
D) False – dependencies must always be manually entered by a scheduler; AI cannot suggest them  

---

### Answer Key & Explanations

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | B | AI is a drafting and validation assistant, not an autonomous planner. |
| 2 | B | Curing time is a common omission; AI can flag it. |
| 3 | B | Case study: air monitoring and infection control barriers were added by AI. |
| 4 | B | Crane erection before lifting steel is a typical finish‑to‑start dependency. |
| 5 | B | AI does not perform CPM calculations; use dedicated software for that. |
| 6 | A | Identifying typically forgotten activities = gap analysis. |
| 7 | B | AI duration estimates are rough and must be validated. |
| 8 | A | ChatGPT/Claude generate text, not CPM calculations. |
| 9 | B | AI has broad training on many project types and can surface common omissions. |
| 10 | B | AI dependency suggestions must be reviewed – they can be wrong. |

---

## Daily Reflection

### Key Takeaways
- AI excels at generating initial WBS drafts, identifying missing activities, and suggesting logical dependencies.
- Always combine AI output with domain expertise – the human adds project‑specific knowledge.
- AI does not replace scheduling software (P6, MS Project) for critical path, resources, or tracking.
- The “gap analysis” prompt (asking what’s missing) is one of the most valuable techniques.

### Discussion Questions
1. What is a recent project where the initial plan missed a key activity? Could AI have caught it?
2. How detailed should an AI‑generated WBS be before handoff to a scheduler?
3. If AI can suggest missing activities, does that reduce the need for experienced planners – or change their role?

### Industry Insight
> *“The best project planners of 2030 will not be the ones who can manually build a WBS from memory. They will be the ones who know how to prompt AI to uncover blind spots and then apply critical judgment to the AI’s suggestions.”*
> — *Future of Construction Planning*, CMAA, 2025

---

## Instructor Materials (Summary for Day 11)

### Teaching Script (3‑min opening)
> *“Welcome to Module 3 – Project Management. We start with planning. You’ll learn how to turn a sentence of scope into a detailed WBS in 2 minutes, and more importantly, how to catch what the AI missed. Spoiler: AI is fast, but you’re the safety net.”*

### Common Questions & Answers

| Question | Suggested Answer |
|----------|------------------|
| “Can AI generate a Primavera XER file?” | Not directly. But you can export AI‑generated activities as CSV and import into P6. |
| “How do I prevent AI from inventing activities that don’t make sense for my site?” | Provide specific constraints: “This is a nighttime road project with lane closures – no blasting.” |
| “Is AI planning suitable for design‑build?” | Yes – AI can integrate design and construction activities, but you must prompt for iterative design milestones. |

### Demonstration Suggestion
- Live: Take a simple scope (“Build a concrete patio, 20’x20’, with footings”), ask AI for a WBS. Then ask “What’s missing?” Show the difference between first and second answer.

---

## Student Materials (Checklist for Day 11)

- [ ] Hands‑On Activity: Two AI outputs + critique
- [ ] Daily Assignment: AI‑assisted project plan (prompt, raw output, edited version, reflection)
- [ ] Quiz answers (self‑graded)
- [ ] Reflection: One way you will change how you create WBS

---

## LMS‑Ready Markdown Note

File: `Day11_AI_Project_Planning.md`. Next: Day 12 – AI in Scheduling.

---

*End of Day 11 — Ready for Day 12: AI in Scheduling*
Here is the complete **Day 7** of the 30-Day Course: *AI in Construction*, continuing Module 2 (AI Productivity Tools) with a focus on prompt engineering.

---

# Day 7: Prompt Engineering for Construction

## Day Information

| Item | Details |
|------|---------|
| **Day Number** | 7 |
| **Module Title** | Module 2: AI Productivity Tools |
| **Learning Objectives** | 1. Understand what a prompt is and how LLMs interpret instructions.<br>2. Apply core prompt engineering techniques: role, context, specificity, format, iteration.<br>3. Write effective prompts for construction tasks (RFIs, safety talks, schedules, code queries).<br>4. Avoid common pitfalls (vague instructions, missing constraints, over‑trust). |
| **Estimated Study Time** | 2 hours |
| **Difficulty Level** | Beginner |

---

## Lesson Content

### 1. Concept Overview

**What is Prompt Engineering?**

A *prompt* is the instruction you give to an LLM (ChatGPT, Claude, Gemini). Prompt engineering is the practice of designing prompts to get accurate, useful, and structured outputs – especially critical in construction where precision matters.

**Why Prompt Engineering Matters in Construction**

A vague prompt → vague or wrong output → rework or risk.

**Example:**
- **Bad prompt:** “Write a safety report.”
- **Good prompt:** “You are a safety manager on a bridge pier construction project. Write a daily safety report for June 5, 2025. Include: worker count, PPE compliance rate, one near‑miss, and three corrective actions. Use bullet points.”

**Core Prompt Engineering Techniques**

| Technique | Description | Construction Example |
|-----------|-------------|----------------------|
| **Role assignment** | Tell the AI who it is | “You are a senior estimator with 20 years of experience in heavy civil.” |
| **Context setting** | Provide background info | “This is a 10‑story residential building in seismic zone D.” |
| **Specificity** | Exact numbers, units, references | “List max W/C ratio as 0.45 per ACI 318‑19 Section 5.3.” |
| **Output format** | Define structure | “Output as a markdown table with columns: Task, Duration, Predecessor.” |
| **Constraints** | Limits and boundaries | “Do not suggest methods requiring hot work after 3 PM.” |
| **Examples (few‑shot)** | Give a sample input/output | “Example: Question: ‘Rebar grade?’ → Answer: ‘Grade 60.’ Now answer this similar question…” |
| **Chain‑of‑thought** | Ask for reasoning steps | “First, list the relevant code sections. Then, apply them to this scenario.” |

**Common Prompt Pitfalls (and Fixes)**

| Pitfall | Example | Fix |
|---------|---------|-----|
| Vague | “Help me with concrete.” | “Explain acceptable slump range for pumped concrete (4‑inch max aggregate).” |
| Missing role | “Write a change order.” | “You are a project engineer. Write a change order for additional rock excavation. Use standard AIA format.” |
| No format | “List safety rules.” | “List 5 OSHA scaffold safety rules as bullet points, each with a penalty for violation.” |
| Over‑trust | “Is this design safe?” | “Identify potential safety concerns in this description, but state that final approval requires a licensed engineer.” |

### 2. Industry Applications

**How Prompt Engineering Applies Across Sectors**

| Sector | Task | Well‑Engineered Prompt |
|--------|------|------------------------|
| **Buildings** | Draft a submittal review comment | “You are a structural engineer. Review this rebar shop drawing. The spec requires #5 bars @ 12″ OC. The drawing shows @ 14″ OC. Write a rejection comment that cites the spec section and asks for resubmission within 3 days.” |
| **Infrastructure** | Generate a work zone traffic control plan summary | “Act as a traffic engineer. For a 2‑lane highway closure (one lane closed, one lane open), list the required MUTCD signs, taper lengths for 45 mph, and flagger positions. Output as a numbered list.” |
| **Roads** | Create a daily asphalt paving log template | “Create a fillable table for an asphalt paving daily log. Include: date, tonnage placed, air temperature, surface temperature, roller type, number of passes. Use markdown format.” |
| **Bridges** | Summarize inspection findings | “You are a bridge inspector. Summarize the following notes into 3 categories: structural issues, maintenance needs, and urgent actions. Be concise. Input notes: [paste notes]” |
| **Water Systems** | Write a confined space entry permit | “Act as a safety officer. Draft a confined space entry permit for a 48″ diameter storm drain manhole. Include: atmospheric testing requirements (O2, LEL, H2S), rescue plan, and attendant duties. Use a checklist format.” |
| **Industrial Facilities** | Compare pipe support types | “You are a piping designer. Compare variable spring supports vs constant spring supports for a high‑temperature steam line (600°F, 8″ pipe). List pros, cons, and typical applications. Output as a table.” |

### 3. Practical Examples

**Scenario A (Bad Prompt → Rework):**  
Engineer asks ChatGPT: *“Write an RFI.”*  
AI returns a generic, one‑line RFI with no attachments, no urgency, no spec reference. Engineer spends 10 minutes fixing it.

**Scenario B (Good Prompt → Ready for Review):**  
Engineer asks: *“You are a project engineer on a hospital expansion. Write an RFI to the structural engineer of record. Question: Can we use #6 bars instead of #8 bars in slab‑on‑grade due to availability? Reference ACI 318‑19 Section 7.6. Attach a table comparing moment capacity. Request response within 5 days. Use professional tone.”*  
AI returns a complete RFI draft, ready after 2 minutes of editing.

**Scenario C (Chain‑of‑Thought for Code Interpretation):**  
Prompt: *“First, list IBC 2024 requirements for fire‑rated glazing in exit stairwells. Then, apply those requirements to a 10‑story building with an enclosed stair. Finally, state whether a 45‑minute fire‑rated glass is acceptable. Show your reasoning.”*  
AI outputs step‑by‑step reasoning, making it easy to catch errors.

### 4. Case Study (Simulated)

> **Case Study: Standardizing Prompts Across a Large GC**
>
> **Context:** A national GC with 200 project engineers noticed inconsistent AI outputs – some RFIs were excellent, others useless. No standard way to prompt.
>
> **Solution:** The company created a **Prompt Library** for common tasks with templates:
>
> **RFI Prompt Template:**
> ```
> You are a [role] on a [project type] project.
> Draft an RFI to [recipient].
> Question: [specific question].
> Reference: [spec section or drawing number].
> Attachment required: [yes/no – describe].
> Response deadline: [X days].
> Output format: professional letter with bullet points for required info.
> ```
>
> **Safety Talk Template:**
> ```
> You are a safety manager. Write a 5‑minute safety talk on [topic].
> Include: (1) one real‑world example, (2) three key hazards, (3) two mitigation actions, (4) a 2‑question quiz.
> Use simple language for a crew of [English/Spanish/bilingual].
> ```
>
> **Results:**
> - Time to draft RFIs reduced from 15 minutes to 3 minutes average.
> - Consistency improved dramatically: 90% of AI drafts required only minor edits.
> - New engineers ramped up faster using the templates.
>
> **Key takeaway:** Prompt templates are a force multiplier. Document and share them.

### 5. AI Tool Demonstrations

#### Tool 1: ChatGPT / Claude (Iterative Prompt Refinement)

| Aspect | Details |
|--------|---------|
| **Purpose** | All purpose LLM – allows back‑and‑forth refinement |
| **Technique to demonstrate** | Start with a vague prompt, then iteratively add role, context, format, constraints |
| **Construction application** | Begin: “Write a daily report.” Then refine step by step to a detailed, structured daily log |
| **Advantage** | You can see how each added detail improves output |
| **Limitation** | Requires you to know what a good output looks like |

#### Tool 2: Microsoft Copilot (Prompt Integration in M365)

| Aspect | Details |
|--------|---------|
| **Purpose** | Embedded AI in Outlook, Word, Teams, Excel |
| **Prompt technique** | “Draft an email to the client explaining a 2‑day weather delay. Use a professional but apologetic tone. Attach the revised schedule.” |
| **Construction use** | Generate emails, meeting summaries, Excel formula explanations |
| **Advantage** | Works inside tools you already use |
| **Limitation** | Less control over prompt engineering settings than ChatGPT |

#### Tool 3: Anthropic’s Prompt Generator (for complex prompts)

| Aspect | Details |
|--------|---------|
| **Purpose** | Helps you write structured, detailed prompts |
| **Features** | Console includes a “prompt improver” that expands short prompts |
| **Construction use** | Input “compare pile foundations” → AI expands to include load, soil type, cost, schedule |
| **Advantage** | Teaches you what to include |
| **Limitation** | Not free for high volume |

---

## Hands-On Activity (25 minutes)

**Title:** *From Bad Prompt to Great Prompt – Concrete Curing Edition*

**Instructions:**

You need an AI to generate a **daily curing log template** and **instructions** for a concrete slab pour.

**Step 1 – Bad Prompt (run this exactly):**  
Prompt: *“Make a concrete curing sheet.”*  
→ Observe the output. It will likely be vague and incomplete.

**Step 2 – Analyze what’s missing:**  
- No role (who is using this? a superintendent? a quality control tech?)  
- No project context (slab? wall? column? temperature?)  
- No specific units or methods (wet curing? membrane? curing compound?)  
- No output format (table? checklist? paragraphs?)

**Step 3 – Write an improved prompt** using the techniques from today. Include:
- Role (e.g., “You are a concrete quality control specialist”)
- Context (e.g., “This is a 6‑inch thick slab‑on‑grade, air temperature 85°F, using Type I cement”)
- Required elements (e.g., “curing method, start/end time, temperature readings, moisture retention verification”)
- Output format (e.g., “markdown table with hourly rows”)
- Constraints (e.g., “Do not include methods that involve ponding – not allowed on this site”)

**Step 4 – Run the improved prompt** in the same AI tool.

**Step 5 – Compare outputs:** Write 3 sentences on what improved.

**Deliverable:** Paste both prompts and a short comparison.

---

## Daily Assignment

| Element | Details |
|---------|---------|
| **Objective** | Create a reusable prompt template for a construction task of your choice. |
| **Instructions** | 1. Select one common task: (a) daily huddle agenda, (b) change order justification, (c) submittal register summary, (d) equipment daily inspection, or (e) your own.<br>2. Write a **prompt template** with placeholders (e.g., `[project name]`, `[date]`, `[specific hazard]`).<br>3. Apply the template to a realistic scenario (fill in the placeholders) and run it in any LLM.<br>4. Paste the output and write a brief evaluation: what worked well, what needed editing?<br>5. Submit as a single PDF: template + filled example + output + evaluation. |
| **Deliverable** | “Prompt Template for [Task Name]” – 1 to 2 pages |
| **Evaluation Criteria** | (1) Template has clear placeholders, (2) Includes role, context, format, (3) Output is useful, (4) Honest evaluation of AI’s limitations |

---

## Daily Quiz (10 Multiple Choice Questions)

**1.** What is prompt engineering?  
A) Writing code to train an AI model  
B) Designing instructions to get optimal outputs from an LLM  
C) Creating 3D models using generative design  
D) Calibrating sensors for computer vision  

**2.** Which technique is demonstrated by the prompt: “You are a senior estimator with 10 years of experience in wastewater treatment plants.”  
A) Output format specification  
B) Role assignment  
C) Chain‑of‑thought  
D) Negative constraint  

**3.** A vague prompt like “Help me with rebar” is likely to produce:  
A) A precise table of rebar sizes  
B) An overly general or incomplete answer  
C) An error message  
D) A drawing of rebar  

**4.** In the case study (large GC), what was the main benefit of standardizing prompt templates?  
A) Eliminated the need for engineers to review AI output  
B) Reduced RFI drafting time from 15 minutes to 3 minutes and improved consistency  
C) Automatically approved all RFIs  
D) Replaced the project management software  

**5.** Which prompt includes a constraint?  
A) “List OSHA excavation requirements.”  
B) “Do not suggest methods that require a crane – we only have a telehandler.”  
C) “You are a safety officer.”  
D) “Output as a JSON object.”  

**6.** Chain‑of‑thought prompting asks the AI to:  
A) Output only a single word  
B) Show its reasoning steps before giving the final answer  
C) Ignore all previous instructions  
D) Use only training data before 2020  

**7.** An engineer needs an AI to compare two foundation types. Which prompt element is most critical?  
A) The AI’s favorite color  
B) Specific criteria for comparison (cost, schedule, soil suitability, etc.)  
C) A request to generate an image  
D) A 10,000‑word essay on history of foundations  

**8.** “Output as a markdown table with columns: Activity, Duration (days), Predecessor” is an example of:  
A) Role assignment  
B) Output format specification  
C) Context setting  
D) Negative constraint  

**9.** Which statement about prompt engineering is TRUE?  
A) One perfect prompt works for every construction task  
B) Prompt engineering is only useful for code generation  
C) Iterative refinement (starting simple, adding detail) is an effective strategy  
D) Longer prompts always produce better outputs  

**10.** What should you do if an AI’s response to a well‑written prompt is still incorrect?  
A) Assume the AI is always correct  
B) Add “Please be correct” to the prompt  
C) Check for ambiguity, add more specific constraints, or provide an example (few‑shot)  
D) Switch to a different project entirely  

---

### Answer Key & Explanations

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | B | Prompt engineering is designing instructions for LLMs. |
| 2 | B | “You are a senior estimator” assigns a role. |
| 3 | B | Vague prompts yield vague or incomplete answers. |
| 4 | B | Case study explicitly stated time reduction and consistency improvement. |
| 5 | B | “Do not suggest…” is a constraint. |
| 6 | B | Chain‑of‑thought asks for step‑by‑step reasoning. |
| 7 | B | Specific comparison criteria are essential for useful output. |
| 8 | B | Specifying table structure is output format specification. |
| 9 | C | Iterative refinement is a core prompt engineering practice. |
| 10 | C | Add specificity, constraints, or examples to improve accuracy. |

---

## Daily Reflection

### Key Takeaways
- Prompt engineering is a learnable skill – it dramatically improves AI output quality.
- Always include: role, context, specific request, output format, constraints.
- Iterate: start simple, then add details based on what’s missing.
- Even the best prompt does not replace professional judgment – review everything.

### Discussion Questions
1. What is one task you currently do manually that could be accelerated with a well‑engineered prompt template?
2. Have you ever received an AI response that was “technically correct but useless” – why did that happen?
3. Should your company maintain a shared prompt library? What would be the first three templates?

### Industry Insight
> *“In construction, we document everything – RFIs, submittals, daily reports. Prompt engineering is just documentation for how to talk to AI. A library of proven prompts is as valuable as a library of standard details.”*
> — *AI Prompting for Construction Professionals*, Dodge Data & Analytics, 2025

---

## Instructor Materials (Summary for Day 7)

### Teaching Script (3‑min opening)
> *“Yesterday you learned to ask AI for research. Today you learn to ask *well*. The difference between a useless AI answer and a job‑ready draft is usually 30 seconds of prompt engineering. I’ll show you a bad prompt, a good prompt, and a great prompt – all for the same task.”*

### Common Questions & Answers

| Question | Suggested Answer |
|----------|------------------|
| “How long should a prompt be?” | As long as needed to include role, context, format, and constraints – often 3‑8 sentences. |
| “Can I save prompts as templates?” | Absolutely. Many practitioners keep a personal or team prompt library. |
| “Does prompt engineering work for image generation too?” | Yes – similar principles (role, context, constraints) apply to DALL‑E, Midjourney, etc. |

### Demonstration Suggestion
- Live in ChatGPT: Run the “bad prompt” for a daily report, then iteratively improve it line by line. Show how each added sentence improves the output.

---

## Student Materials (Checklist for Day 7)

- [ ] Hands‑On Activity: Bad prompt vs improved prompt + comparison
- [ ] Daily Assignment: Prompt template + filled example + AI output + evaluation
- [ ] Quiz answers (self‑graded)
- [ ] Reflection: One prompt you will use tomorrow

---

## LMS‑Ready Markdown Note

File: `Day7_Prompt_Engineering.md`. Next: Day 8 – Construction Documentation Automation.

---

*End of Day 7 — Ready for Day 8: Construction Documentation Automation*
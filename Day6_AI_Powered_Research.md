Here is the complete **Day 6** of the 30-Day Course: *AI in Construction*, beginning Module 2 (AI Productivity Tools) with a focus on AI-powered research.

---

# Day 6: AI-Powered Research

## Day Information

| Item | Details |
|------|---------|
| **Day Number** | 6 |
| **Module Title** | Module 2: AI Productivity Tools |
| **Learning Objectives** | 1. Use AI tools to accelerate construction‑related research (codes, products, best practices).<br>2. Distinguish between standard LLM responses and grounded search (with citations).<br>3. Apply AI to compare material specifications, equipment, and subcontractor qualifications.<br>4. Critically evaluate AI‑generated research for accuracy and recency. |
| **Estimated Study Time** | 2 hours |
| **Difficulty Level** | Beginner |

---

## Lesson Content

### 1. Concept Overview

**What is AI‑Powered Research for Construction?**

Traditional construction research involves:
- Browsing manufacturer websites
- Scanning PDF code books (IBC, ACI, AISC, OSHA)
- Reading forum threads (Reddit, Eng-Tips)
- Calling vendors for lead times

AI‑powered research replaces *searching and filtering* with *synthesizing and answering* – but requires verification.

**Three Levels of AI Research Tools**

| Level | Example Tools | How It Works | Best For |
|-------|---------------|--------------|----------|
| **Standard LLM** | ChatGPT, Claude (no web search) | Model internal knowledge only (may be outdated) | General concepts, document analysis (if you upload PDF) |
| **Grounded Search** | Perplexity.ai, Bing Chat, Gemini with Google grounding | Retrieves current web pages, summarizes with citations | Product specs, code updates, local requirements |
| **Specialized Research** | Consensus (academic papers), Elicit, Scite | Searches peer‑reviewed journals, provides citations | Technical validation, research reports |

**Key Capabilities for Construction Professionals**

- **Code & standard lookup:** “What is the minimum rebar cover for a parking garage slab per ACI 318‑19?”
- **Product comparison:** “Compare Type I vs Type II Portland cement for cold weather pouring – list pros, cons, and cost impact.”
- **Methodology research:** “What are three proven methods to reduce thermal cracking in mass concrete foundations?”
- **Local requirements:** “Find the current noise ordinance for construction in Austin, TX (effective 2025).”
- **Equipment specs:** “What is the typical fuel burn rate for a Cat 336 excavator under heavy load?”

### 2. Industry Applications

**How AI Research Applies Across Sectors**

| Sector | Research Question | AI Tool + Approach |
|--------|------------------|--------------------|
| **Buildings** | “What is the fire‑resistance rating required for a stairwell in a 12‑story hotel (IBC 2024)?” | Perplexity with citation to IBC section |
| **Infrastructure** | “Compare carbon footprint of steel girder vs precast concrete for a 200‑ft bridge span.” | Consensus (academic studies) + LLM summary |
| **Roads** | “What is the current price range for PG 64‑22 asphalt binder in the Midwest?” | Gemini grounded search (market reports) |
| **Bridges** | “What are the AASHTO requirements for approach slab settlement tolerances?” | Upload AASHTO PDF to Claude, then ask |
| **Water Systems** | “What is the best practice for joint waterproofing in a 10‑ft diameter RCP storm drain?” | Perplexity + manufacturer datasheets |
| **Industrial Facilities** | “Find three case studies of AI‑based compressor predictive maintenance in petrochemical plants.” | Elicit (academic + industry papers) |

### 3. Practical Examples

**Scenario A (Code Research – Saving Hours):**  
An electrical engineer needs to know the conduit fill allowance for a new hospital wing. Instead of opening a 500‑page NEC PDF, they ask Claude (uploaded NEC 2023): *“What is the maximum percentage of conduit fill for 3 THHN conductors (4 AWG) in EMT?”* Claude returns the table from Chapter 9 with citation. Time: 30 seconds vs. 15 minutes of hunting.

**Scenario B (Product Comparison):**  
A project manager is choosing between two formwork systems. They ask Perplexity: *“Compare Doka Frami Xtra vs PERI Trio – weight per panel, max fresh concrete pressure, rental cost per month in Texas.”* The AI returns a comparison table with links to both manufacturer spec sheets.

**Scenario C (Method Validation):**  
A structural engineer wants to validate a post‑tensioned slab edge distance. They use Consensus (AI for academic papers) to find 5 peer‑reviewed studies on “punching shear at edge columns with PT.” The AI provides one‑sentence summaries and links to the original papers.

### 4. Case Study (Simulated)

> **Case Study: Using AI Research to Select an Alternative Concrete Mix**
>
> **Context:** A mid‑sized GC is bidding on a water treatment plant. The spec requires a low‑heat Portland cement to reduce thermal cracking in massive walls (3 ft thick). The original supplier is 200 miles away – expensive haul.
>
> **Task:** Find an equivalent or better mix using local materials, without violating the spec.
>
> **AI research process:**
> 1. **Upload spec PDF to Claude** and ask: *“What are the mandatory performance criteria for low‑heat cement, not brand names?”* → AI extracts: max heat of hydration 75 cal/g at 7 days, max tricalcium aluminate (C3A) 8%.
> 2. **Ask Perplexity:** *“Which cement types meet 75 cal/g heat of hydration? List ASTM C150 types.”* → AI returns Type IV (low heat) and modified Type II.
> 3. **Ask Gemini (grounded):** *“What is the price and availability of Type IV cement within 100 miles of Phoenix, AZ?”* → Returns two local suppliers, contact info, approximate pricing.
> 4. **Validate:** Team calls suppliers, orders trial mix, tests at local lab. Matches performance.
>
> **Result:** Alternative mix cost 12% less in hauling. AI research reduced the sourcing process from 2 weeks to 3 days.
>
> **Lesson:** AI does not replace lab tests or supplier calls – but accelerates the search and comparison.

### 5. AI Tool Demonstrations

#### Tool 1: Perplexity.ai (Grounded Research with Citations)

| Aspect | Details |
|--------|---------|
| **Purpose** | AI search engine that answers with current web results and provides footnoted citations |
| **Key Features** | Free tier, source links, focused on factual Q&A, can search academic papers (Pro mode) |
| **Construction Application** | “What is the latest OSHA silica rule for concrete cutting (effective date and required control methods)?” – returns citations to OSHA website |
| **Advantages** | Reduces hallucinations via sources; always current |
| **Limitations** | Limited file upload; less creative than ChatGPT |

#### Tool 2: Gemini (Google) with “Google it” grounding

| Aspect | Details |
|--------|---------|
| **Purpose** | General LLM that can enable real‑time Google search |
| **Key Features** | Up to 2M context; can check a box to “include Google search results” for grounding |
| **Construction Application** | “Find current diesel fuel prices in major US cities (today) – output as table” |
| **Advantages** | Seamless with Google Workspace; can pull from recent news |
| **Limitations** | May still produce uncited info; manual grounding required |

#### Tool 3: Consensus (for Academic / Technical Research)

| Aspect | Details |
|--------|---------|
| **Purpose** | AI tool that searches millions of peer‑reviewed papers and returns evidence‑based answers |
| **Key Features** | Filters by study type (e.g., RCT, meta‑analysis), provides direct quotes, shows sample sizes |
| **Construction Application** | “What does research say about the effect of fly ash replacement on concrete chloride permeability?” – returns summary of 8 papers |
| **Advantages** | No hallucinated papers – only real citations |
| **Limitations** | Focused on academic literature, not codes or products; may require subscription for full access |

---

## Hands-On Activity (20 minutes)

**Title:** *Product & Code Research Race*

**Instructions (use a free AI research tool – Perplexity.ai recommended, or Gemini with grounding):**

1. **Prompt 1 (code lookup):**  
   *“Find the current OSHA requirement for guardrail height on a scaffold (construction industry). Provide the specific standard number (e.g., 1926.xxx) and the exact measurement. Include a citation link.”*  
   → Write down the answer and the source.

2. **Prompt 2 (product comparison):**  
   *“Compare Hilti TE 6‑A22 hammer drill vs DeWalt DCH133. List: weight, max concrete drilling diameter, battery voltage, approximate price. Output as a table.”*

3. **Prompt 3 (methodology):**  
   *“What are three accepted methods to test compaction of granular fill under a slab‑on‑grade? Include typical acceptance criteria (e.g., % of max dry density).”*

4. **Critical check:** For each answer, click through to at least one citation. Does the citation actually support the claim? If not, note the discrepancy.

**Deliverable:** A short note (3–5 sentences) on whether any AI answer was inaccurate or missing a citation.

---

## Daily Assignment

| Element | Details |
|---------|---------|
| **Objective** | Use AI research to solve a real (or simulated) construction product selection problem. |
| **Instructions** | 1. Choose one scenario: (a) select a fall protection harness for bridge work, (b) find a waterproofing membrane for a below‑grade parking garage, or (c) identify three suppliers of self‑consolidating concrete within 200 miles of your city.<br>2. Use Perplexity.ai (or Gemini with grounding) to research. Run at least 3 distinct prompts.<br>3. Document your prompts and the AI responses. Then verify at least one factual claim using a primary source (manufacturer website, code book, etc.).<br>4. Submit a 1‑page summary: (a) final recommendation, (b) AI‑provided evidence, (c) your verification result. |
| **Deliverable** | “AI Research Log for [Product/Decision]” – 1 page PDF |
| **Evaluation Criteria** | (1) Logical research prompts, (2) Correct use of grounded search, (3) Verification step performed, (4) Clear recommendation based on evidence |

---

## Daily Quiz (10 Multiple Choice Questions)

**1.** Which AI tool is specifically designed to provide citations and ground answers in current web content?  
A) ChatGPT (default model)  
B) Perplexity.ai  
C) Midjourney  
D) GitHub Copilot  

**2.** A project engineer needs the latest seismic design requirements for a hospital in Los Angeles. The best approach is:  
A) Ask ChatGPT without web search (hoping its training data includes 2025 codes)  
B) Use Perplexity.ai and ask for citations to California Building Code sections  
C) Ask DALL‑E to generate a diagram  
D) Use an LLM to write a speculative memo  

**3.** In the case study (water treatment plant), what was the primary benefit of AI research?  
A) Replaced all material testing  
B) Reduced supplier sourcing time from 2 weeks to 3 days  
C) Eliminated the need for a structural engineer  
D) Automatically purchased the cement  

**4.** Which statement about “hallucination” in AI research tools is TRUE?  
A) Grounded search (with citations) eliminates hallucinations completely  
B) Even grounded tools can misinterpret sources or cite irrelevant links – always verify  
C) Hallucinations only happen with image generation  
D) Free tools never hallucinate  

**5.** You want to find peer‑reviewed academic papers about “self‑healing concrete using bacteria.” Which tool is most appropriate?  
A) Midjourney  
B) Consensus or Elicit  
C) Microsoft Copilot (free)  
D) YOLOv8  

**6.** Which AI feature reduces the risk of outdated information when researching construction codes?  
A) Fine‑tuning on historical data  
B) Enabling real‑time web search / grounding  
C) Using a larger context window  
D) Disabling all safety filters  

**7.** A superintendent asks: “What is the current recommended cure time for 4000 psi concrete at 50°F?” The AI should ideally:  
A) Guess based on old data  
B) Retrieve current ACI tables or manufacturer guidelines and cite them  
C) Only answer if the user provides a photo  
D) Refuse to answer because concrete is dangerous  

**8.** Which of the following is a limitation of using Perplexity.ai for construction research?  
A) It cannot read any PDFs or external files (free tier limited)  
B) It cannot produce tables  
C) It cannot access the internet  
D) It only works in English  

**9.** When comparing products using AI research, the most reliable method is:  
A) Trust the AI’s first answer without question  
B) Ask for a table, then verify at least one data point against the cited source  
C) Use an image generator to draw the product  
D) Only ask yes/no questions  

**10.** In the hands‑on activity, what was the purpose of clicking through to citations?  
A) To check if the AI correctly extracted information from the source  
B) To increase the AI’s context window  
C) To train a new model  
D) To convert the output to Spanish  

---

### Answer Key & Explanations

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | B | Perplexity is built for grounded, cited answers. |
| 2 | B | Grounded search with code citations is safest; default ChatGPT may be outdated. |
| 3 | B | Case study explicitly reduced sourcing time. |
| 4 | B | Grounding reduces but does not eliminate hallucinations. |
| 5 | B | Consensus and Elicit specialize in academic literature. |
| 6 | B | Web search/grounding retrieves current information. |
| 7 | B | Ideal AI research retrieves and cites authoritative sources. |
| 8 | A | Free Perplexity has limited file upload; it does access the internet and produces tables. |
| 9 | B | Verification against cited sources is essential. |
| 10 | A | Checking citations validates the AI’s accuracy. |

---

## Daily Reflection

### Key Takeaways
- AI research is fastest for *known questions with existing answers* (codes, product specs, methods).
- Always use grounded search (Perplexity, Gemini with Google) for current information.
- For peer‑reviewed literature, use specialized tools like Consensus.
- Verification is non‑negotiable: AI is a research assistant, not a final authority.

### Discussion Questions
1. What is one construction research task you perform weekly that could be cut from 1 hour to 5 minutes with AI?
2. Have you ever received an incorrect answer from an AI about a building code? What happened?
3. Should AI research tools be allowed to replace direct code reading for licensed professionals? Why or why not?

### Industry Insight
> *“The most dangerous phrase in AI‑enabled construction is ‘the AI said it was fine.’ Research tools are magnifying glasses, not crystal balls. They accelerate finding the answer – but the engineer still owns the answer.”*
> — *AI for Construction Professionals*, CII Research Team, 2024

---

## Instructor Materials (Summary for Day 6)

### Teaching Script (3‑min opening)
> *“You’ve used Google. You’ve used Ctrl+F in a PDF. AI research is like Google on steroids – it reads, summarizes, and cites for you. But it also lies sometimes. Today you’ll learn how to use AI to find code sections, compare products, and vet academic studies – and how to catch the lies.”*

### Common Questions & Answers

| Question | Suggested Answer |
|----------|------------------|
| “Can I use AI research for permit submittals?” | To gather supporting information, yes – but you must verify and cite primary sources. |
| “Which tool is best for local building codes?” | Gemini with grounding (Google search) often finds local municipal code websites; Perplexity also good. |
| “How do I know if an AI result is hallucinated?” | Click the citations. If a claim lacks a citation or the citation doesn’t support it, it’s suspect. |

### Demonstration Suggestion
- Live compare: ask the same question (“OSHA excavation slope requirement”) to standard ChatGPT, then to Perplexity. Show the difference in citations and specificity.

---

## Student Materials (Checklist for Day 6)

- [ ] Hands‑On Activity: Product & code research prompts + notes on citation accuracy
- [ ] Daily Assignment: AI Research Log (1 page)
- [ ] Quiz answers (self‑graded)
- [ ] Reflection: One new research habit you will adopt

---

## LMS‑Ready Markdown Note

File: `Day6_AI_Powered_Research.md`. Next: Day 7 – Prompt Engineering for Construction.

---

*End of Day 6 — Proceed to Day 7: Prompt Engineering for Construction*
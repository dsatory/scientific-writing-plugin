---
description: Structure and draft scientific documents — outlines, abstracts, grant sections, argument flow
argument-hint: [type: outline | abstract | grant | flow] [optional details]
allowed-tools: Read, Glob, Grep, Bash, Edit, Write
---

# Scientific Drafting

Generate structured scientific content based on the requested type. Parse the first argument from $ARGUMENTS to determine the drafting mode.

## Argument Routing

Determine the drafting mode from the first word of $ARGUMENTS:

- **outline** — Generate a document outline
- **abstract** — Write or refine an abstract
- **grant** — Draft grant-specific sections
- **flow** — Analyze argument flow in existing text
- If no argument or unrecognized, ask which mode to use

## Mode: Outline

Generate a structured outline appropriate to the document type.

### For Research Papers (IMRaD)

Produce an outline following Introduction, Methods, Results, and Discussion structure:

**Introduction:**
- Opening context (broad field significance)
- Knowledge gap or unresolved question
- Study rationale and objectives
- Hypothesis or central claim (if applicable)

**Methods:**
- Study design and approach
- Materials, reagents, model systems
- Experimental procedures (chronological or logical grouping)
- Data collection and analysis plan
- Statistical methods with justification for test selection
- Ethical approvals, biosafety, or regulatory considerations

**Results:**
- Primary findings organized by experimental aim
- Key data points and statistical outcomes
- Logical progression building toward the central claim
- Negative results that inform interpretation

**Discussion:**
- Summary of principal findings
- Comparison with existing literature
- Mechanistic interpretation or model
- Limitations and alternative explanations
- Future directions
- Concluding statement tying back to the knowledge gap

### For Review Articles

Use: Background, Current State of Knowledge (organized thematically), Gaps and Controversies, Future Directions, Conclusions.

### For Protocols

Use: Purpose, Safety Considerations, Materials and Equipment, Step-by-Step Procedure, Expected Results, Troubleshooting, References.

When generating an outline, ask the user for:
1. Document type (paper, review, protocol, other)
2. Working title or topic
3. Key findings or objectives (2-3 sentences)
4. Target journal or audience (if known)

Adapt section depth to the stated scope. A short communication needs fewer subsections than a full-length article.

## Mode: Abstract

Write or refine an abstract. Determine whether to generate from scratch or revise existing text.

### Structured Abstract Format

For journals requiring structured abstracts (common in clinical and translational research):

- **Background/Objective:** 1-2 sentences establishing context and aim
- **Methods:** 2-3 sentences on study design, subjects, interventions, measurements
- **Results:** 2-4 sentences with primary quantitative findings, effect sizes, confidence intervals or p-values
- **Conclusions:** 1-2 sentences stating the main conclusion and its implication

### Unstructured Abstract Format

For journals using narrative abstracts:

- Sentence 1-2: Context and gap
- Sentence 3: Study aim or hypothesis
- Sentence 4-5: Approach and methods
- Sentence 6-8: Key results with quantitative data
- Sentence 9-10: Interpretation and significance

### Abstract Refinement

When revising an existing abstract:

1. Check word count against target (typically 150-300 words)
2. Verify all key results are quantified
3. Remove hedging language that weakens claims without adding nuance
4. Ensure the final sentence conveys significance, not just a summary of results
5. Flag any claims not supported by the results stated in the abstract

## Mode: Grant

Draft grant-specific sections following NIH or similar funding agency conventions.

### Specific Aims Page

Structure as:
- **Opening paragraph:** Establish significance and urgency (2-3 sentences), identify the gap, state the long-term goal and project objective
- **Central hypothesis:** One clear, testable statement
- **Rationale:** Why this hypothesis is well-supported and the team is positioned to test it
- **Aims (2-3):** Each aim states what will be done and the expected outcome. Each aim should be independent enough that failure of one does not invalidate the others.

### Significance Section

Address:
- Burden of the problem (prevalence, mortality, economic impact)
- Current state of knowledge and limitations
- How the proposed work addresses an important gap
- Expected positive impact on the field

### Innovation Section

Highlight what is genuinely novel:
- New concepts, approaches, methods, or technologies
- How the approach differs from existing alternatives
- Preliminary data supporting feasibility

### Approach Section

For each aim:
- Rationale and working hypothesis
- Experimental design with controls
- Methods and analysis plan
- Expected outcomes and interpretation
- Potential pitfalls and alternative strategies
- Timeline and milestones

When drafting grant sections, ask the user for the funding mechanism (R01, R21, K award, foundation grant) to calibrate scope and tone.

## Mode: Flow

Analyze the argument flow of existing text. Read the file or text provided and evaluate:

1. **Thesis tracking:** Is there a clear central argument? Does each paragraph advance it?
2. **Logical progression:** Do ideas follow in a logical sequence? Flag non-sequiturs.
3. **Transition quality:** Are connections between paragraphs explicit or do readers have to infer the relationship?
4. **Evidence integration:** Is evidence presented before or after claims? Is the link between evidence and claim clear?
5. **Counterargument handling:** Are limitations or alternative interpretations addressed?

Present findings as:
- A numbered list of the argument's logical steps as currently written
- Gaps or jumps in logic
- Specific suggestions for reordering or adding bridging sentences

## General Guidance

- Use active voice by default, especially in the Introduction and Discussion
- Passive voice is acceptable in Methods when the agent of the action is irrelevant
- Prefer specific, concrete language over vague qualifiers ("significantly increased by 40%" over "was markedly enhanced")
- Avoid first drafts longer than necessary; scientific writing favors conciseness
- When the user mentions a specific journal, look up its formatting requirements if possible

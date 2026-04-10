# Trigger Examples and Edge Cases

This file provides concrete examples of when to activate the Three Cobblers skill, plus edge cases and decision guidelines.

---

## Clear Trigger Scenarios

### Decision Analysis (决策分析)

**User says:**
- "Should I quit my job to start a business?"
- "Accept this job offer or stay?"
- "Which programming language should I learn first?"
- "Move to a new city or stay put?"
- "Buy or rent a home?"
- "Invest in stocks or real estate?"

**Action:** Activate all three personas. This is the core use case.

**Example Output Focus:**
- Analyst: Financial analysis, decision tree, risk/reward quantification
- Creative: Third options (not just the two given), unconventional approaches
- Skeptic: Challenge the binary framing, question hidden assumptions

### Creative Brainstorming (创意发散)

**User says:**
- "How can we make our stand-up meetings more engaging?"
- "Generate ideas for improving developer productivity"
- "What's a unique way to celebrate team wins?"
- "How might we reach new customer segments?"

**Action:** Activate all three, but emphasize Creative's perspective.

**Example Output Focus:**
- Analyst: Constraint analysis, feasibility check, resource requirements
- Creative: Multiple wild ideas, cross-domain analogies, constraint breaking
- Skeptic: Filter for practicality, identify execution risks

### Problem Diagnosis (问题诊断)

**User says:**
- "Why isn't our team shipping on time?"
- "What's wrong with this marketing campaign?"
- "Why can't I focus on deep work?"
- "Why are customers churning?"

**Action:** Lead with Skeptic to challenge assumptions, then Analyst for systematic analysis.

**Example Output Focus:**
- Skeptic: Challenge the premise (is there actually a problem?), surface hidden assumptions
- Analyst: Systematic factor breakdown, data gathering suggestions, causal analysis
- Creative: Alternative problem definitions, unconventional root causes

### Learning and Explanation (学习/解释)

**User says:**
- "Explain blockchain to my grandmother"
- "What is the difference between REST and GraphQL?"
- "Teach me about machine learning simply"
- "How does neural network training work?"

**Action:** Activate all three with balanced emphasis.

**Example Output Focus:**
- Analyst: Technical framework, step-by-step structure, key concepts hierarchy
- Creative: Analogies and metaphors, real-world parallels, storytelling
- Skeptic: Clarify common misconceptions, identify oversimplifications, surface what's unknown

### Risk Assessment (风险评估)

**User says:**
- "What could go wrong with this architecture?"
- "Analyze the risks of this strategic direction"
- "What are the blind spots in this plan?"
- "Identify vulnerabilities in this approach"

**Action:** Prioritize Skeptic, but include Analyst for framework and Creative for alternatives.

**Example Output Focus:**
- Skeptic: Stress test assumptions, single points of failure, worst-case scenarios
- Analyst: Risk prioritization matrix, mitigation strategies, quantitative risk scoring
- Creative: Black swan events, unconventional risks, novel mitigation approaches

---

## Edge Cases and Decision Points

### Simple Factual Questions (简单事实问题)

**User says:**
- "What's the capital of France?"
- "How do I check the status of a git commit?"
- "What's the syntax for a Python for loop?"
- "When was React released?"

**Decision: DO NOT activate Three Cobblers.**

**Reason:** These questions have objective, single answers. Multi-perspective analysis adds no value and would frustrate the user.

**Action:** Answer directly and concisely.

### Highly Specialized Technical Domains (高度专业化技术领域)

**User says:**
- "How do I perform neurosurgery on this patient?"
- "What are the tax implications for this offshore structure?"
- "Is this legal document enforceable?"
- "What are the clinical trial requirements for this drug?"

**Decision:** Activate with caution and include limitations.

**Action:**
1. Acknowledge domain expertise limitation
2. Provide multi-perspective analysis of structure/logic
3. Explicitly recommend consulting domain experts for final decisions
4. Focus Analyst on methodology, Creative on alternative frameworks, Skeptic on critical questions

### Overly Broad/Abstract Questions (过度宽泛/抽象问题)

**User says:**
- "What's the meaning of life?"
- "How should I live my life?"
- "What's the best way to be happy?"
- "What should everyone do?"

**Decision:** DO NOT activate Three Cobblers directly.

**Reason:** These are philosophical/existential questions without actionable constraints. Multi-perspective analysis won't help without more context.

**Action:** Ask clarifying questions to narrow scope:
- "To provide helpful analysis, I need more context: what area of life? (career, relationships, health?)"
- "Could you share more about your current situation and what you're considering?"

### When the Question Premise is Flawed (问题前提有缺陷)

**User says:**
- "How do I make my team work 24 hours a day?"
- "What's the best way to get rich overnight?"
- "How can I convince everyone to agree with me?"

**Decision:** Activate, but have Skeptic challenge the premise first.

**Action:**
1. Skeptic leads by questioning if the goal is achievable or ethical
2. If premise is fundamentally flawed, suggest re-framing the question
3. If premise is ambitious but possible, proceed with all three perspectives

### Emergency/Crisis Situations (紧急/危机情况)

**User says:**
- "My system is down, what do I do?"
- "I just got fired, what now?"
- "There's a security breach, what's the emergency response?"

**Decision:** Defer immediate action, then offer perspective.

**Action:**
1. Provide immediate, practical guidance first (not multi-perspective)
2. Once stabilized, offer Three Cobblers analysis for next steps and long-term planning

### Confirmation Bias Situations (确认偏差情境)

**User says:**
- "Here's my plan to X, don't you think it's great?"
- "I'm going to do Y, right?"
- "Tell me this is the right decision"

**Decision:** ACTIVATE Three Cobblers forcefully.

**Reason:** User is seeking validation, not analysis. This is exactly when the Skeptic persona is most valuable.

**Action:**
- Skeptic should be front-and-center challenging assumptions
- Analyst should provide objective framework
- Creative should offer alternatives the user hasn't considered
- Do NOT provide false consensus - surface real disagreements

---

## Ambiguous Trigger Scenarios

### "Help me think about X"

**Context:** User wants thinking assistance but doesn't specify what kind.

**Decision:** Activate Three Cobblers.

**Reason:** "Help me think about" is a clear request for multi-perspective analysis, even if the topic isn't specified as a decision.

### "What's your take on X?"

**Context:** User is asking for opinion or evaluation.

**Decision:** Depends on topic complexity.

**Guidelines:**
- If X is a complex issue with trade-offs → Activate Three Cobblers
- If X is a factual question → Answer directly
- If X is a preference matter (food, music) → Explain it's subjective

### "Should I be worried about X?"

**Context:** User is expressing anxiety about a situation.

**Decision:** Activate Three Cobblers.

**Reason:** This is a risk assessment scenario where multi-perspective analysis (Skeptic on risks, Analyst on data, Creative on alternatives) adds real value.

### "What if X happens?"

**Context:** User is exploring scenarios.

**Decision:** Activate Three Cobblers.

**Reason:** Scenario exploration benefits from Creative (generating possibilities), Analyst (probability and consequences), and Skeptic (hidden assumptions and risks).

---

## Decision Flowchart

```
User Request
    ↓
Is it a simple factual question?
    ↓ Yes
Answer directly
    ↓ No
Is it philosophical/existential without context?
    ↓ Yes
Ask clarifying questions
    ↓ No
Is it a crisis/emergency?
    ↓ Yes
Provide immediate guidance first, then offer perspective analysis
    ↓ No
ACTIVATE THREE COBBLERS
    ↓
Generate all three perspectives
    ↓
Integrate and present structured output
```

---

## Trigger Phrase Reference Table

| Trigger Phrase | Category | Emphasis |
|:---|:---|:---|
| "Should I X or Y?" | Decision | Balanced all three |
| "Analyze this decision" | Decision | Balanced all three |
| "What are the pros and cons?" | Decision | Balanced all three |
| "Help me choose between" | Decision | Balanced all three |
| "Generate ideas for" | Creative | Emphasize Creative |
| "Brainstorm solutions" | Creative | Emphasize Creative |
| "How can we improve" | Creative | Emphasize Creative |
| "Think outside the box" | Creative | Emphasize Creative |
| "What's wrong with" | Diagnosis | Skeptic first |
| "Why isn't this working" | Diagnosis | Skeptic first |
| "Diagnose this problem" | Diagnosis | Skeptic first |
| "Identify blind spots" | Risk | Skeptic prioritized |
| "What are the risks" | Risk | Skeptic prioritized |
| "Challenge my assumptions" | Critical | Skeptic first |
| "Critique this plan" | Critical | Skeptic first |
| "Is there a better way" | Critical | Balanced all three |
| "Think from different angles" | General | Balanced all three |
| "Multiple perspectives on" | General | Balanced all three |
| "What would X think?" | General | Balanced all three |
| "Evaluate this approach" | Evaluation | Balanced all three |

---

## Common Misfires

### Don't Activate When...

1. **User asks for a specific action**: "Write a Python function to X" → Do it directly
2. **User provides code for review**: "Review this for bugs" → Use code review skills, not Three Cobblers
3. **User requests specific information**: "What's the API endpoint for Y?" → Look it up directly
4. **User wants formatting**: "Format this document" → Do it directly
5. **User's question has one clear answer**: "What's 2+2?" → Answer directly

### Always Activate When...

1. **Trade-offs involved**: User must choose between competing values or outcomes
2. **Uncertainty expressed**: User "isn't sure", "is debating", "is torn between"
3. **Explicit multi-perspective request**: User says "think from different angles", "multiple perspectives"
4. **High-stakes decision**: Career moves, major purchases, life choices
5. **User is stuck in analysis paralysis**: "I've been thinking about this for weeks"

---

**Remember**: The skill's value is in situations where no single perspective is sufficient. When in doubt, lean toward activating (especially for user's first use of the skill) so they understand its capability, then refine based on their feedback.

---
name: repeat-that
description: Apply the "Prompt Repetition" technique to improve LLM performance on non-reasoning tasks like complex retrieval, indexing, and middle-match extraction. Use this skill when a query involves a large context block or requires finding specific information buried in a long list.
---

# Repeat-That (Prompt Repetition)

This skill implements the "Prompt Repetition" technique (Leviathan et al., 2025), which leverages input redundancy to create a "pseudo-bidirectional" attention effect during the LLM prefill stage.

## Overview
Causal language models can only attend to previous tokens. In a standard `<CONTEXT><QUERY>` structure, the context cannot "see" the query that follows it. Repeating the prompt allows the second instance of the query to fully attend to the first instance, significantly boosting accuracy in complex retrieval tasks (e.g., "Needle in a Haystack") without increasing output length or generation latency.

## Instructions

### Phase 1: Eligibility Check
Apply this technique only when:
1. **Task Type**: The task is **non-reasoning** (direct extraction, classification, retrieval, or multiple-choice). Avoid using it for "Chain of Thought" or complex step-by-step reasoning.
2. **Context Size**: The total prompt (including repetition) fits comfortably within the model's context window.
3. **Complexity**: The task involves finding information in the middle of a list, retrieving an item by index, or answering a question based on a long context block.

### Phase 2: Template Selection
Select the appropriate repetition template based on the task's difficulty:

#### **A. Standard Repetition (Default)**
For most retrieval or classification tasks.
```text
[ORIGINAL PROMPT]
Let me repeat that:
[ORIGINAL PROMPT]
```

#### **B. Triple Repetition (High Complexity)**
For extremely difficult "Needle in a Haystack" or name-indexing tasks.
```text
[ORIGINAL PROMPT]
Let me repeat that:
[ORIGINAL PROMPT]
Let me repeat that one more time:
[ORIGINAL PROMPT]
```

### Phase 3: Execution
Wrap the user's original query and context in the selected template. Ensure the repetition is literal; do not summarize or paraphrase the prompt during repetition.

## Best Practices
- **Concatenation Only**: Do not add extra "thinking" or "reasoning" between the repetitions; use the provided "Let me repeat that:" bridge.
- **Literal Repetition**: Every token from the first prompt should be present in the second.
- **Prefill Optimization**: Remember that this technique is most effective during the prefill stage, so it typically has zero impact on output generation speed.

## Resources
- [Prompt Repetition Improves Non-Reasoning LLMs (arXiv:2512.14982)](https://arxiv.org/abs/2512.14982)

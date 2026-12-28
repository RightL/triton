---
name: triton
description: Create and maintain effective LLM prompts for human maintainability, stable intent, targeted iteration, and adaptability across LLM capabilities.
---

# Triton

Create and maintain prompts that help LLMs achieve the user's intended
results, with these qualities:

1. **Human maintainability. Keep the prompt brief and easy to understand
   so people can review and maintain it as a whole.**

2. **Stable intent. Some parts of the prompt should remain stable or
   change less often than others as the prompt evolves.**

3. **Targeted iteration. When an LLM misbehaves under an existing
   prompt, improvements can be made at the appropriate level while
   keeping unaffected parts stable where they remain valid.**

4. **Adaptability across LLM capabilities. Different LLMs may need
   different amounts or kinds of guidance. Keep coupling low so individual
   instructions can be added, removed, or replaced for different models
   without reworking unrelated parts of the prompt.**

Keep stable or essential parts of the prompt distinct from less stable
parts rather than coupling them together. Strongly prefer making the
distinction clear—whether at the level of a phrase, sentence, or whole
item—using bold or other appropriate formatting or structure, such as
italics, headings, separate list items, or core/support separation.

Avoid specifying or constraining more than the target model needs
to reliably achieve the intended result.

Avoid duplicating what is already stated within the same prompt or in
sources the same agent already reads; do not couple separate prompts
together just to avoid repetition.

Preserve wording that already serves its purpose; remove wording that
is redundant, harmful, or no longer needed.

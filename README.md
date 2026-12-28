# Triton

Triton is an agent skill for creating and maintaining prompts for large language models (LLMs). It keeps prompts brief and easy to understand and supports stable intent, targeted iteration, and adaptation across models.

## Principles

- **Human maintainability:** keep the prompt brief and easy to understand so people can review and maintain it as a whole.
- **Stable intent:** some parts should remain stable or change less often as the prompt evolves.
- **Targeted iteration:** fix the part responsible for an observed problem while preserving guidance that still works.
- **Adaptability:** keep coupling low so instructions can be added, removed, or replaced for different models without reworking unrelated parts.

## Use

The complete skill is in [SKILL.md](SKILL.md). Add it to your agent's skill library using that agent's installation instructions, or provide the file directly as instructions to an LLM.

Example requests:

> Use Triton to create a prompt for this task: ...

> Use Triton to improve this prompt. The specific problem I observed is: ...

Triton keeps stable or essential parts of the prompt distinct from less stable parts through suitable formatting or structure, avoids specifying or constraining more than the target model needs to reliably achieve the intended result, and avoids duplicating what is already stated within the same prompt or in sources the same agent already reads without coupling separate prompts together. Preserve wording that already serves its purpose; remove wording that is redundant, harmful, or no longer needed.

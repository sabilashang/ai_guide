## 4) Exploration: Parameters and Model Switching

### Parameters
- **Temperature**: Controls randomness. Lower (e.g., 0.1–0.3) = focused, deterministic; higher (e.g., 0.7–1.0) = diverse, creative. Try 0.2 vs 0.8 and compare tone and variety.
- **Max tokens**: Limits output length. Lower values encourage concise answers; higher values allow fuller reasoning, examples, or long formats.

If the UI exposes these controls, change them and resubmit the same prompts to observe differences.

### Model Switching
- Try `openai/gpt-oss-20b:free` and, if available, another open model. Different models vary in writing style, safety behavior, and reasoning depth.

### Suggested Mini-Experiments
- Run the same USER prompt with temperature 0.2 vs 0.8.
- Enforce a 120-token limit, then remove it. Compare completeness and structure.
- Switch models for the same prompt. Note differences in tone and detail.

### Reflection
- What did you notice when you increased temperature from 0.2 to 0.8?
- How did max tokens affect completeness and verbosity?
- What changed when you switched models?


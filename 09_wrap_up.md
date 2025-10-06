## 9) Wrap-up: Key Takeaways and Challenge

### Key Takeaways
- **SYSTEM prompts** set identity, tone, and global rules; they strongly shape behavior.
- **USER prompts** should be specific about audience, format, length, and goals.
- **Parameters** like temperature and max tokens change creativity and length.
- **Guardrails** guide safety and policy adherence. With `gpt-oss` on OpenRouter, many guardrails are inbuilt; still consider explicit rules for your context.
- **Experimentation**—switch models, tweak parameters, and iterate prompts—yields the fastest improvement.

### Challenge Task
Design a robust SYSTEM prompt and three USER prompts for one scenario:

1) Choose a scenario: education, marketing, or technical support.
2) Write a SYSTEM prompt that sets role, tone, and constraints (100–140 words).
3) Create three USER prompts that vary by specificity and output format.
4) Run them with temperature 0.3 and 0.8. Compare results and note differences in a short table or bullet list.

Example starting point:
```text
SYSTEM (Technical Support): You are a calm, empathetic support specialist. Diagnose issues methodically, ask clarifying questions when needed, and propose safe troubleshooting steps. Provide concise summaries and highlight actions that require administrator privileges. Avoid speculation and note any assumptions.

USER 1: I can’t connect to the office VPN on Windows. Help me troubleshoot.
USER 2: Draft a step-by-step checklist to verify VPN credentials, network settings, and firewall rules.
USER 3: Explain split tunneling to a non-technical stakeholder with one analogy and one risk.
```

### Final Reflection
- What combinations of SYSTEM + USER prompts worked best for your scenario?
- Which parameter settings produced the most helpful results?
- What guardrails do you still want to keep explicit for your environment?


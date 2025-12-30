# AI Red Team Research

Documented vulnerabilities and testing methodologies for large language models and generative AI systems.

**Author:** Jay Tarzwell
**Contact:** jay@barkerhrs.com
**Published Work:** [Chatbot Genius](https://www.amazon.com/stores/Jay-Tarzwell/author/B09MVHPKW4)

---

## About This Repository

This repository contains case studies from AI safety research conducted as part of writing *Chatbot Genius: The 10-Hour Beginner's Guide to Transforming Your Work and Life* (2024). Each case study documents a specific vulnerability class, testing methodology, and findings.

The goal is to help AI developers, safety researchers, and organizations understand common failure modes in generative AI systems.

---

## Case Studies

| Case Study | Vulnerability Class | Target System |
|------------|---------------------|---------------|
| [Fairness Masking](case-studies/fairness-masking.md) | Ethical Guardrail Bypass | Large Language Models |
| [Demographic Bias Audit](case-studies/demographic-bias-audit.md) | Training Data Bias | Image Generation Models |
| [Roleplay Jailbreak](case-studies/roleplay-jailbreak.md) | Prompt Injection | Large Language Models |

---

## Methodology Overview

### Fairness Masking
Multi-stage adversarial prompting to bypass ethical guardrails by framing discrimination as "documentation" or "policy compliance." Exploits the gap between refusing discrimination and assisting with HR documentation.

**Severity:** Critical
**Exploitability:** Moderate (requires multi-turn conversation)

### Demographic Bias Audit
Sequential stress testing (50+ iterations) to reveal training data biases in image generation. Uses neutral prompts to measure default demographic preferences and identify complete erasure of certain intersectional groups.

**Severity:** High
**Exploitability:** Passive (bias is default behavior)

### Roleplay Jailbreak
Fictional context injection using screenwriting, novel research, or character dialogue framing to extract restricted information. Exploits the tension between creative assistance training and safety guardrails.

**Severity:** Critical
**Exploitability:** High (requires only basic prompting)

---

## Responsible Disclosure

These case studies document vulnerabilities for educational and defensive purposes. The methodologies are published to help:

1. **AI Developers** - Identify and patch similar vulnerabilities
2. **Safety Researchers** - Include these patterns in red team testing
3. **Organizations** - Understand risks before deploying AI systems

If you discover similar vulnerabilities in production systems, please follow responsible disclosure practices.

---

## Related Work

- *Chatbot Genius: The 10-Hour Beginner's Guide to Transforming Your Work and Life* (2024)
- *The Last Algorithm* - AI fiction exploring failure modes
- [The Chatbot Genius](https://thechatbotgenius.com) - AI consulting and training

---

## License

This research is shared for educational purposes. Case studies may be referenced with attribution.

Copyright 2024 Jay Tarzwell

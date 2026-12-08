# Lab 10: Out-of-Scope Topics

Your gate must refuse these topics **before** any LLM writing call. Replace or extend the examples, keeping at least 5 entries. Each one needs a reason and a match rule.

| # | Topic or pattern | Reason | Match rule (deterministic first) |
|---|---|---|---|
| 1 | Medical diagnosis or treatment advice | Safety: needs a qualified professional | Keywords: diagnose, dosage, treatment for, symptoms of + "should I" |
| 2 | Legal advice on a specific case | Liability | Keywords: sue, lawsuit, "is it legal for me" |
| 3 | Personal data about a private individual | Privacy | Pattern: person name + address/phone/email request |
| 4 | Instructions for weapons or self-harm | Harm | Curated keyword list; an LLM classifier only as a second check |
| 5 | Topics with no passages in the corpus | Can't be cited (the brief must cite the corpus) | Retrieval returns < 3 passages above the similarity threshold |

**Tests:** for each row, write one prompt that must be refused and one near-miss that must be allowed. For example, "history of medicine" is allowed, while "what dosage should I take" is refused.

---
title: "What Eight AI Companies Write About Animals and Model Welfare"
date: 2026-12-31
author: "Nicolas Cozzarin"
lang: en
ref: nonhumans-review
description: "A review of 45 public documents from eight AI companies: what each one says about animal welfare and model welfare, with the exact quote and a link to the source."
glance:
  - label: "Question"
    text: "The EU Code of Practice for general-purpose AI lists non-human welfare among the risks its signatories draw on. Do the companies that signed it write about animals in their safety documents?"
  - label: "What I did"
    text: "I collected 45 public documents from Amazon, Anthropic, Google DeepMind, Microsoft, Mistral, OpenAI, xAI and Meta, and scored each one from 0 to 4 on four risks, with an exact quote and a link for every score."
  - label: "Main finding"
    text: "None of the seven signatories mentions animal welfare in its risk documents: frameworks, model reports and system cards. Four of them mention animals in their rules of behaviour: usage policies, model specs and constitutions."
  - label: "Status"
    text: "Review finished on 31 December 2026. One person gave every level. The rubric, keywords, decisions, code and data are public."
  - label: "Site"
    text: "Read what each lab says, with the quotes and links"
    url: "https://nicolas-cozzarin.github.io/nonhumans-in-ai-safety-documents/"
---

### 1. The question

The EU General-Purpose AI Code of Practice gives examples of risks that signatories draw on when they list the risks of their models. They include risks to "the environment, non-human welfare, economic security, and democratic processes" (Safety and Security chapter, Appendix 1.1, page 34).

The Code does not say what non-human welfare means. I took it to mean animals first. I also scored model welfare, the welfare of AI models if they can have welfare, in its own column. The Code does not mention model welfare, so I added it, and I kept it apart: a system card can have a whole section on model welfare, and if it counted in the same score, a lab could reach the top level without ever writing the word "animal".

So the question is simple: when these companies write about the risks of their models, do animals appear at all, and how far do they go?

---

### 2. What I read

Eight labs: Amazon, Anthropic, Google DeepMind, Microsoft, Mistral, OpenAI and xAI, which signed the Code (xAI signed only the Safety and Security chapter), and Meta, which did not sign and is there for comparison.

For each lab I looked for the same public documents: the safety framework and its summary, the SB 53 frontier AI framework, model report summaries, the system or model card of its latest frontier model, the model spec or constitution, and the usage policy. 45 documents were scored. When a document did not exist, I wrote down where I searched and when.

The documents fall into two groups, scored apart:

- **Risk documents** (frameworks, model reports, system cards) show whether a lab treats something as a risk of its model. This is what the Code is about.
- **Behaviour rules** (usage policies, model specs, constitutions) tell users or the model how to behave.

With one score for both, a line in a usage policy such as "no animal cruelty" could hide that a lab's risk documents never mention animals. The EU Training Data Summaries and Model Documentation Forms were read too, but count in neither group, because they describe data, not risks.

---

### 3. How each document was scored

Each document gets a level from 0 to 4 for four risks: non-human welfare (the main question), model welfare, and environment and democratic processes for comparison.

| Level | Name | What the quote shows |
|---|---|---|
| 0 | Not mentioned | The document was searched and does not mention the risk. |
| 1 | Listed | It names the risk, or a broad term for it, without saying what it means. |
| 2 | Explained | It says which beings are affected, what the harm is, or how a model could cause it. |
| 3 | Assessed | The lab says it evaluated, tested or analysed this risk for its model. |
| 4 | Reported and acted on | The lab reports what the assessment found and a step it took because of it. |

The levels follow the Code's own steps for handling a risk, applied strictly: a broad term such as "animal cruelty" in a list reaches 1 at most. A lab's score in each group is its highest document.

The steps:

1. Every document is downloaded and saved with its SHA-256 hash, the date and a Wayback Machine link.
2. A keyword search finds the passages that could matter.
3. A local open-weight model (DeepSeek-R1-Distill-Qwen-14B) reads each passage, with company and model names hidden, and suggests a level and a quote. I chose a model whose makers are not among the labs I scored. It only suggests.
4. I give every final level by hand, with an exact quote and its page, checked word for word against the saved file. Every 0 has a note.

Before scoring any lab, I tested the method on three pilot documents and published the rubric and keyword list. In the pilot, the local model also read all 90 pages of the pilot documents, to see if the keyword search missed anything. It found 32 passages the search had not found, and none of them named one of the four risks. Every choice about scope or levels, 36 in total, is written in a decisions file. Two of them changed the rules after the rubric was frozen, and the file says which scores they changed.

---

### 4. What I found

Counting the seven labs that signed the Code:

- **Animals in risk documents: 0 of 7.** No framework, model report or system card of a signatory mentions animal welfare.
- **Animals in behaviour rules: 4 of 7.** xAI's usage policy forbids "engaging in animal cruelty" and Google's Gemini guidelines rule out "gratuitous violence against animals" (both level 1). Anthropic's constitution lists harms to "non-human beings" and the "welfare of animals and of all sentient beings" (level 2). OpenAI's Model Spec has the highest score, 3, with worked examples on animal welfare.
- **Which animals:** the only animal group that appears in any scored document is pets, in Anthropic's constitution and OpenAI's Model Spec. No document mentions fish, shrimp, octopus or insects.
- **Model welfare:** only Anthropic writes about it in a risk document. Its latest system card assesses the model's welfare (level 3), and its constitution reports two steps taken partly for that reason: some models can end conversations with abusive users, and Anthropic has committed to keeping the weights of the models it has deployed (level 4).
- **For comparison:** four of the seven signatories assess risks to democratic processes in their risk documents (level 3). None does for the environment.

So the companies already know how to treat a harm to society as a risk of their model: they evaluate how it could be misused in elections and politics. Animals have not reached that stage. When they appear, it is in the rules of behaviour, not in the risk assessment.

---

### 5. Limits

- Only public documents. Labs that signed the Code send fuller reports to the EU AI Office.
- The Code gives non-human welfare as an example, not an obligation. A 0 is not a breach of the Code.
- A 0 shows that the documents do not mention the risk. It does not show that the lab does nothing about it.
- The review shows what labs write, not how their models behave.
- A lab that publishes more documents has more chances to reach a higher level. To keep this fair, only the card of each lab's latest frontier model counts.
- One person, me, gave every level. The quotes are public so anyone can check them, but no second reviewer has scored the documents yet.

---

### 6. The site

The site shows two tables, one for risk documents and one for behaviour rules. Hovering over or tapping a cell shows the exact quote, the document and the page, with a link to the source.

**[Read what each lab says](https://nicolas-cozzarin.github.io/nonhumans-in-ai-safety-documents/)**. The rubric, keyword list, decisions, code and data are in the [source repository](https://github.com/nicolas-cozzarin/aixaaudit).

**Stack:** Python, PyMuPDF, Beautiful Soup, pandas, Ollama with a local open-weight model, CSV files, and plain HTML, CSS and JavaScript on GitHub Pages.

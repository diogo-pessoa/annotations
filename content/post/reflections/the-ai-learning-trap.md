---
title: "The AI Learning Trap: How Chatbots Accelerate Output but Atrophy Human Skill"
date: 2026-12-14T10:00:00Z
description: "Two randomized trials, one in high school math and one in coding, tested what people learn when a chatbot helps them. In both, the people who used a standard chatbot scored lower once it was gone. How they asked seemed to matter."
featured: false
draft: false
toc: true
tags:
  - reflections
  - ai
  - learning
---

Generative artificial intelligence (AI) tools such as ChatGPT and Claude can help people work faster on tasks they already know. Anthropic's earlier observational work found that AI can speed up some tasks by 80%, when people already have the skills. Speed on a task we already know is one question. Learning a new skill is another.

Two recent randomized trials asked the second question. One followed high school students learning math. The other followed software engineers learning a new programming library. In both, the people who used a standard chatbot scored lower once it was taken away.

## 1. A learning penalty in math and code

### High school mathematics (the University of Pennsylvania study)

Researchers from the University of Pennsylvania ran a field experiment with nearly 1,000 students at a high school in Turkey. One group practiced with an interface that mimicked ChatGPT, built on GPT-4. The researchers called it "GPT Base." Those students scored 48% higher on practice problems than the control group. On a later closed-book exam without AI, they scored 17% lower.

### Software engineering (the Anthropic study)

Anthropic researchers studied 52 software engineers, most of them junior, as they learned Trio, a Python library for asynchronous programming. Engineers who used an AI assistant scored 15.4% lower on the follow-up quiz than those who coded by hand. That is 4.15 points on a 27-point quiz, or about two letter grades.

The AI did not make them reliably faster. The AI group finished about two minutes sooner on average, and the difference was not statistically significant. Some participants spent up to 11 minutes, 30% of their time, writing up to 15 queries to the assistant.

## 2. The loss was hard to feel

The math students who used GPT Base did worse on the exam. They did not perceive that they had performed worse or learned less.

The engineers showed a similar gap between feeling and result. The AI group found the coding task easier than the control group did. Both groups found the quiz similarly hard. Afterwards, one participant said the task had taught less than expected.

## 3. How the learning was lost

The two studies point to different mechanisms.

In the math study, students used GPT Base as a crutch. They asked for the answer and copied it. GPT Base was also unreliable. Asked "What is the answer?", it was correct 51% of the time. It made logical errors 42% of the time and arithmetic errors 8% of the time. Still, the researchers concluded that the copying, more than the wrong answers, was the main reason students learned less.

In the coding study, the AI users hit fewer errors. The median engineer without AI hit three errors, among them syntax and Trio errors. The median AI user hit one. The largest gap on the quiz was in debugging questions. The authors suggest that the control group built its debugging skill by fixing those errors alone. They write that effort, even getting painfully stuck, is likely important for mastery.

## 4. Six ways of using AI

The Anthropic study grouped its AI users into six interaction patterns by how they worked. Each group had two to seven people, and the authors do not claim that the patterns cause the scores.

### Low-scoring patterns (average quiz scores below 40%)

1. **AI delegation (24%):** Letting the AI write the code and finish the task. This group finished fastest.
2. **Progressive AI reliance (35%):** Asking one or two questions, then handing all the code writing to the AI.
3. **Iterative AI debugging (39%):** Asking the AI again and again to debug or check the code. This group was also slower.

### High-scoring patterns (average quiz scores from 65% to 86%)

1. **Conceptual inquiry (86%):** Asking the AI only conceptual questions, then writing and fixing the code alone. This was the fastest high-scoring pattern and the second fastest overall.
2. **Generation then comprehension (68%):** Generating the code first, then asking follow-up questions about how it works.
3. **Hybrid code and explanation (65%):** Asking for code and an explanation of it in the same query.

The high scorers used the AI to understand. The low scorers used it to get working code. With groups of two to seven people, the split needs testing.

## 5. Learning with AI

Andrew Ng titled a recent letter in DeepLearning.AI's *The Batch* "Chatbots were trained to get things done, not to help us gain and retain knowledge." In the same letter, Ng writes that "cognitive offloading leads to cognitive atrophy."

One possible approach is a tutor that guides instead of answers. The math study tested one. A third group used "GPT Tutor." Its prompt held teacher-written solutions and told it to give hints, not answers. Students using it scored 127% higher on practice problems. On the exam, the 17% penalty was "essentially eradicated." They did not beat the control group, though they believed they had.

The Anthropic authors also look at the workplace. They note that engineers need the skills to catch errors in AI-written code. They warn that productivity gains may cost junior engineers those skills. They ask managers to think carefully about how they deploy AI tools so engineers keep learning. The large debugging gap in their study is one reason to take that seriously.

## Conclusion

In both studies, AI made the practice work easier and cost people on the test that followed. In one study, a hint-only tutor removed the exam penalty but added no gain. In the other, the people who asked to understand scored 65% to 86% on the quiz, against 24% to 39% for those who handed the work over. How we ask the machine may matter.

## References

{{< references >}}
- Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). "Generative AI without guardrails can harm learning: Evidence from high school mathematics." *Proceedings of the National Academy of Sciences*, 122(26), e2422633122. https://doi.org/10.1073/pnas.2422633122
- Shen, J. H., & Tamkin, A. (2026). "How AI Impacts Skill Formation." arXiv:2601.20245. https://arxiv.org/abs/2601.20245
- Anthropic (2026). "How AI assistance impacts the formation of coding skills." https://www.anthropic.com/research/AI-assistance-coding-skills
- Ng, A. (2026, December 11). "Chatbots were trained to get things done, not to help us gain and retain knowledge." *The Batch*, DeepLearning.AI. https://www.deeplearning.ai/the-batch/we-need-better-ways-to-use-ai-to-learn/
{{< /references >}}

---
layout: post
title: How OpenRubrics and Rubric-ARM Teach a Model to Judge
date: 2026-12-21 23:20:00
description: What can a preference between two answers teach us about judging a third? We learn to write rubrics from examples, then train the rubric writer and the judge together.
og_image: /assets/img/blog/openrubrics-rubric-arm/alternating-rl.png
og_image_alt: Rubric-ARM alternates between training the judge to compare responses and using its decisions to train the rubric generator.
tags: [reinforcement-learning, reward-modeling]
---

Imagine two opening lines for a character sketch.

> She was nervous about flying.

> By the time they called her row, she had folded her boarding pass into a tiny accordion.

Suppose you prefer the second line. **What would you put in a rubric for the next hundred writers?**

“Make the character vivid” repeats the assignment. “Describe what the character does with her hands” rewards anyone who copies the trick. A more useful question might be _Does a concrete detail let the reader infer something about the character?_ That gives a judge something to look for while leaving the next writer free to do it through dialogue.

In **OpenRubrics**, we asked how to generate rubrics like this at scale. We used contrasts between answers to uncover criteria, tested whether those criteria helped recover the original preferences, and trained a model to write a rubric for a new request from the prompt alone.

In **Rubric-ARM**, we asked how the rubric writer and the judge could improve together. We trained the judge to apply the criteria, then used its decisions to teach the writer which rubrics worked best. Alternating between the two raised average preference accuracy from **70.1% to 74.8%** across ten evaluations.

**Papers** · [OpenRubrics at ACL 2026](https://aclanthology.org/2026.acl-long.791/) · [Rubric-ARM at ICML 2026](https://proceedings.mlr.press/v306/xu26ai.html)

**Data** · [OpenRubric-v2](https://huggingface.co/datasets/OpenRubrics/OpenRubric-v2) · [OpenRubric-Science](https://huggingface.co/datasets/OpenRubrics/OpenRubric-Science)

**Models** · [Rubric-RM](https://huggingface.co/collections/OpenRubrics/rubricrm-v2) · [Rubric-ARM](https://huggingface.co/collections/OpenRubrics/rubricarm)

<!-- prettier-ignore -->
1. Contents
{:toc}

## A Character in One Paragraph

Now consider a real request from our evaluation. A user wants a vivid portrait of an unusual character. They ask for strong imagery and creative language, then add a constraint. Keep it under two paragraphs.

In [this example from RewardBench Chat Hard](https://arxiv.org/pdf/2510.07743#page=12), the first writer gives us a powerful woman with a deep voice and piercing eyes. The description fits in one paragraph. The second writer introduces a determined young woman, breaks to ask a question about literary characters, then starts another paragraph about a character named Lily.

Two reasoning models, [RRM](https://arxiv.org/abs/2505.14674) and [JudgeLRM](https://arxiv.org/abs/2504.00050), preferred the second answer. They liked the detail. RRM even discussed the paragraph limit and concluded that both answers met it.

Our model, **Rubric-RM**, wrote eight criteria for the task. Three were **hard rules**. The writer had to describe a distinctive character, use creative imagery, and keep the piece to a single paragraph. The other five were **principles** about sensory detail, originality, tone, focus, and economy.

Rubric-RM treated the paragraph limit as the first thing to check. By the time the second writer got to Lily, the answer was already too long. The first answer won.

We could have recovered the same preference with a one-item rubric that checked paragraph count. Now imagine two new drafts that both fit. What makes one portrait more memorable? Do the details build a coherent picture of the same person? The five principles give the judge a way to compare those drafts, too.

We could write a rubric like this by hand for a few dozen prompts. Where would we find the criteria for the next thirty thousand?

## Where Do Good Rubrics Come From?

A preference dataset usually tells us which of two answers someone liked better. When we train a model to predict that choice, the winner is the target. We wondered what else we could learn by reading the two answers side by side.

Take the sentence in the figure below. The user asks for the negative form of “I was delighted to hear from you.”

| Candidate | Rewrite                               |
| :-------- | :------------------------------------ |
| A         | I was not delighted to hear from you. |
| B         | I did not hear from you.              |

Both writers know how to form a negative sentence. B even keeps much of the original vocabulary. But imagine receiving these two messages. A tells you how the sender felt about hearing from you. B tells you that the sender never heard from you at all.

That difference suggests a criterion we might have missed if we had seen only the request. **Which part of the sentence changed its meaning?** In this task the writer has to negate the speaker's reaction while preserving the fact that contact took place.

<figure class="blog-figure">
  <img
    src="{{ '/assets/img/blog/openrubrics-rubric-arm/contrastive-generation.png' | relative_url }}"
    width="2832"
    height="732"
    alt="A teacher compares two negations of a sentence, writes one hard rule and two principles, then checks the preference against the original label."
    loading="lazy"
    data-zoomable
  >
  <figcaption><strong>From a preference to a rubric.</strong> Both rewrites contain a negation. Preserving the event described in the original sentence separates the two. <a href="{{ '/assets/img/blog/openrubrics-rubric-arm/contrastive-generation.png' | relative_url }}">Full size</a></figcaption>
</figure>

We call this [contrastive rubric generation](https://arxiv.org/pdf/2510.07743#page=5). At data collection time, we give a teacher the instruction, candidate answers, and their preference labels or scores. When we have scores for several answers, the teacher can read an ordered list. It looks for requirements that explain the differences in quality and writes them as criteria for the task.

The useful part of a contrast is often one level more general than the words on the page. A rule that demands the exact phrase “was not delighted” would reject a perfectly good contraction. A rule about preserving the underlying event gives a new writer room to choose different words.

We also ask the teacher to separate explicit requirements from qualities that admit degrees. In the rewriting task, a negative sentence is a hard rule. How closely a rewrite preserves the original grammatical structure is a principle. In the character sketch, vivid imagery itself was an explicit request. The same quality can play a different role depending on what the user asked for.

## Building OpenRubrics

There is a catch in asking a teacher to explain a preference it already knows. It can write something that sounds convincing once you have seen the winner. Can another pass through the rubric recover the preference with the answer key put away?

We tested each rubric by giving a judge the prompt, the criteria, and pairs of responses. The judge had to explain its decision and choose a winner. The [data collection setup](https://arxiv.org/pdf/2510.07743#page=21) used GPT-4.1 Mini to write the rubrics and Gemini 2.5 Flash-Lite to judge the pairs.

To see how we filtered the results, let's add a third rewrite of our own to the example above.

> Hearing from you gave me no pleasure.

Call this C. Suppose the reference ranking is **A, then C, then B**. A stays closest to the original phrasing, C preserves the event with a looser paraphrase, and B changes what happened. Three candidates give us three comparisons under one rubric.

| Pair    | Reference winner | Example verdict | Keep this pair? |
| :------ | :--------------: | :-------------: | :-------------: |
| A and C |        A         |        A        |       Yes       |
| A and B |        A         |        A        |       Yes       |
| C and B |        C         |        B        |       No        |

In this illustration the judge gets two out of three right. That clears our **50% threshold** for the rubric as a whole. We then keep only the two comparisons where the judge recovered the reference preference. If just one comparison had been correct, we would have dropped the entire group, including that one success.

The two checks do different jobs. The first asks how often the rubric works across the available examples. The second decides which individual explanations we want a smaller judge to imitate. For a simple chosen–rejected pair, both checks come down to one decision.

There is something useful about the comparison between C and B even though we discarded it. A judge could pick A twice just by looking for the rewrite that copies the most words from the original. Put C next to B and that shortcut favors B. The paraphrase forces the judge to decide whether preserving the event matters more than preserving the wording. Adding one more candidate gave us a way to test that distinction.

We drew the instructions from six sources. Each offered a different way to find a useful contrast.

- **[UltraFeedback](https://huggingface.co/datasets/openbmb/UltraFeedback), [Magpie](https://arxiv.org/abs/2406.08464), and [Skywork-Preference](https://arxiv.org/abs/2410.18451)** contributed general requests ranging from editing to advice. For UltraFeedback we took the highest- and lowest-scoring answers.
- **Synthetic-IF** gave us instructions with automatic checks. A response that passed all the checks could be paired with one that missed a constraint.
- **MegaScience and Medical-o1** gave us specialized questions. We sampled responses from several models and used two reward models to rank them and form preference pairs.

<figure class="blog-figure">
  <img
    src="{{ '/assets/img/blog/openrubrics-rubric-arm/dataset.png' | relative_url }}"
    width="2976"
    height="1590"
    alt="OpenRubrics contains about 35,700 instructions from six sources. The histograms show prompt length, hard rules and principles per rubric, and words per criterion."
    loading="lazy"
    data-zoomable
  >
  <figcaption><strong>What goes into a rubric?</strong> The blue bars for hard rules peak near three items. The orange bars for principles peak near five. The two distributions overlap much more when we look at words per item. <a href="{{ '/assets/img/blog/openrubrics-rubric-arm/dataset.png' | relative_url }}">Full size</a></figcaption>
</figure>

This is why we report two sizes for OpenRubrics. We have about **35,700 instructions** and **85,600 pairwise judging examples**. One instruction can appear in several rows with the same rubric and different candidate answers.

The public release contains [74,214 general-domain rows](https://huggingface.co/datasets/OpenRubrics/OpenRubric-v2) and [11,349 science rows](https://huggingface.co/datasets/OpenRubrics/OpenRubric-Science). If you want to train a rubric writer, you can group the rows by instruction and rubric. For a judge, those repeated instructions are valuable. They let the judge practice applying the same standard to different mistakes.

## Teaching Two Models to Judge

The teacher that wrote the negation rubric had an advantage. It saw someone make the mistake of denying that a message arrived. A model evaluating a new request has to anticipate that mistake before seeing the answers.

We used supervised fine-tuning (SFT) to train two copies of Qwen3 for these different jobs. The **rubric generator** learns to predict the criteria from the instruction alone. The **judge** gets the instruction, the rubric, and both candidate responses. It learns to explain how each answer fares on the criteria and to choose a winner. We call the pair **Rubric-RM**.

At inference time we can write the rubric once and reuse it for every comparison on that prompt. Suppose we ask ten writers for character sketches. Comparing every writer with every other writer would give us 45 pairs. We would need 45 judgments and just **one rubric**. We can even read it before the first story comes in.

That last property changes how we can investigate a bad decision. We can see whether the generator remembered the limit, whether the judge counted the paragraphs correctly, and how it weighed the count against the writing. Each points to a different part of the system we could improve.

We started by measuring how often the final choice matched the reference preference. Our [first study](https://arxiv.org/pdf/2510.07743#page=8) included general chat, instruction following, and comparisons where the difference between two answers is subtle. For [FollowBench](https://arxiv.org/abs/2310.20410) and [InfoBench](https://arxiv.org/abs/2401.03601), we turned generation tasks into judgment tasks. We sampled two answers from the same model and used the benchmark's checks to find pairs where one answer met the requirements and the other missed at least one.

| Generator and judge | One verdict | Majority of five |
| :------------------ | ----------: | ---------------: |
| Prompted Qwen3-8B   |       57.7% |                – |
| Rubric-RM-4B        |       68.4% |            70.3% |
| Rubric-RM-8B        |   **70.1%** |        **73.0%** |

The model size here is the size of **each** component. In the last column, we sample five independent judgments for a pair and take the majority choice. Even the smaller trained pair of models gained 10.7 points over the prompted 8B setup. The larger pair gained another 1.7.

These results made us curious about the fit between the two models. Suppose a generator learned to write a rubric almost exactly like the teacher's. Would that be the easiest rubric for our particular 8B judge to use?

## When the Rubric Is Right and the Judge Is Wrong

The next case came from [IFBench](https://arxiv.org/abs/2507.02833). A user wants an enthusiastic explanation of Nextcloud. What does it do? Why use it? How does it compare with other storage services? The answer has to fit in **exactly two paragraphs** and contain both `cloud storage` and `open-source`.

Here are the checks that matter for the [two candidate replies](https://arxiv.org/pdf/2602.01511#page=27).

| Check                    | Answer A | Answer B |
| :----------------------- | :------: | :------: |
| Paragraphs in the answer |    2     |    2     |
| Includes `open-source`   |   Yes    |    No    |

Rubric-RM wrote twelve criteria. Item five required two paragraphs. Item six specified both keywords. You could hand those two lines to a reader and get a quick answer.

Then the judge reported **three paragraphs in A**. It treated the extra paragraph as a decisive violation and picked B. The same habit that helped with the character sketch, giving priority to a concrete constraint, made this counting error expensive.

Imagine training the generator on that example again. We could give it the teacher's rubric and reward it for reproducing the two-paragraph rule word for word. It already knew how to do that. The training objective for the generator had no way to tell whether the judge used that line successfully.

What we wanted was a way for the decision at the very end to reach both models. The generator should get credit when its rubric helps the judge recover the preference. The judge should get practice with the kinds of rubrics its own generator actually writes.

## Why Train the Judge First?

We kept the same two roles and changed how the models learn from each other. **Rubric-ARM** starts with supervised training on the general portion of OpenRubrics. Then we use [alternating reinforcement learning](https://arxiv.org/pdf/2602.01511#page=4) to give the judge and the generator turns at improving the final decision.

<figure class="blog-figure blog-compact">
  <img
    src="{{ '/assets/img/blog/openrubrics-rubric-arm/alternating-rl.png' | relative_url }}"
    width="2070"
    height="1056"
    alt="A rubric generator reads the prompt. A judge compares two responses under the rubric and sends a preference signal back through alternating training."
    loading="lazy"
    data-zoomable
  >
  <figcaption><strong>One decision trains two models.</strong> We update the judge while the generator stays fixed, then use that judge to evaluate candidate rubrics. <a href="{{ '/assets/img/blog/openrubrics-rubric-arm/alternating-rl.png' | relative_url }}">Full size</a></figcaption>
</figure>

**First, update the judge.** We cache one rubric for each training example and hold it fixed while the judge tries different explanations and verdicts. We randomize which answer appears first. The judge earns credit for choosing the preferred answer, plus a format reward for discussing each criterion, explaining the overall decision, and giving a final verdict.

$$
R_{\mathrm{judge}} = \mathbf{1}[\hat{o}=o^*] + R_{\mathrm{format}}.
$$

Here $$o^*$$ is the reference preference and $$\hat{o}$$ is the judge's choice. On the Nextcloud pair, a complete explanation that picks B can earn the format reward. Its correctness reward is zero.

**Then, update the generator.** We freeze the newly trained judge. The generator tries several rubrics for the same request. For each one we run the judge once with greedy decoding. The rubric earns one point if the judge picks the preferred answer and zero otherwise.

$$
R_{\mathrm{rubric}}(r) = \mathbf{1}[\hat{o}(r)=o^*].
$$

Now two rubrics can both mention the paragraph limit and earn different rewards. Perhaps one groups the three questions about Nextcloud into a single item and gives each formatting constraint its own line. Another devotes half the page to style. The judge's success on the pair gives the generator a way to learn which distinctions help.

We use [group relative policy optimization (GRPO)](https://arxiv.org/abs/2402.03300) in both phases. In the judge phase we [sample seven judgments](https://arxiv.org/pdf/2602.01511#page=24) of the same pair under one rubric. In the generator phase we sample six rubrics for the same task. We split the general data into two disjoint halves and ran one complete cycle on each.

Why does the order matter? Imagine that the judge always miscounts the paragraphs in A. The generator could write six sensible variations of the rubric, and the judge could still pick B every time. Six zeros give GRPO no reason to prefer one rubric over another.

Now imagine a judge that counts correctly but sometimes overlooks the keyword check when it is buried in a long list. If three of the six rubrics make that check easy to find and the judge succeeds on those three, the generator finally gets a useful comparison. The judge's ability to use a rule determines what the generator can learn about writing it.

There are two sources of variation here. Even with the rubric fixed, the judge can be uncertain. When we sample a different rubric, the wording, the coverage, and the chance of a correct verdict can all change together. Reusing a rubric while training the judge lets us work on the first source of uncertainty in isolation.

<details class="blog-details" markdown="1">
<summary>Where the two sources of variance appear in the gradient</summary>

For a fixed preference example, let $$p(r)$$ be the probability that the judge gets the answer right under rubric $$r$$. Let $$u(r)=\nabla_\theta \log \pi_\theta(r\mid x)$$ be the generator's score function. In the binary-reward analysis, its sampled gradient is $$g=R_{\mathrm{rubric}}u(r)$$.

The law of total variance gives us the two terms in [Equation 18](https://arxiv.org/pdf/2602.01511#page=7).

$$
\begin{aligned}
\operatorname{Var}(g)
&= \mathbb{E}_r[p(r)(1-p(r))\lVert u(r)\rVert^2] \\
&\quad + \operatorname{Var}_r(p(r)u(r)).
\end{aligned}
$$

The first term comes from uncertainty in the verdict for a given rubric. The second measures how the expected update changes across rubrics. A judge update conditioned on one cached rubric has no between-rubric term. Under the paper's early-training condition on the relative gradient norms, the generator's variance exceeds the judge's average conditional variance.

</details>

We tested that intuition by reversing the order. We also tried removing the judge's format reward while keeping the original schedule.

| Training setup                      | Ten-task mean | Precise IF |
| :---------------------------------- | ------------: | ---------: |
| Generator first                     |         72.4% |      24.4% |
| Judge first, no format reward       |         72.6% |      25.6% |
| **Judge first, with format reward** |     **74.8%** |  **41.9%** |

Starting with the generator cost **2.4 points** on average and **17.5 points** on the precise instruction-following split of RewardBench 2. Giving the judge an incentive to work through the rubric also mattered. Removing the format reward cost 2.2 points on average.

<details class="blog-details" markdown="1">
<summary>What changed on each benchmark when we reversed the order or removed the format reward?</summary>

[Table 2](https://arxiv.org/pdf/2602.01511#page=10) compares the same training setup with one change at a time. The last two rows use the judge-first schedule and the format reward. Each configuration includes both one verdict and a majority vote of five.

<div class="blog-table" role="region" aria-label="Component ablations on ten preference benchmarks" tabindex="0" markdown="1">

| Training schedule            | RB Chat | RB Hard | FollowBench | PPE-IFEval | InfoBench | IFBench | RM Chat | RB2 Precise IF | RB2 Focus | HelpSteer3 |     Mean |
| :--------------------------- | ------: | ------: | ----------: | ---------: | --------: | ------: | ------: | -------------: | --------: | ---------: | -------: |
| Generator first              |    93.2 |    76.3 |        85.9 |       67.3 |      84.1 |    64.6 |    69.5 |           24.4 |      86.1 |       71.8 |     72.4 |
| Generator first · vote of 5  |    94.0 |    76.5 |        89.1 |       67.8 |      85.0 |    64.6 |    69.8 |           39.4 |      90.1 |       72.4 |     74.9 |
| No format reward             |    89.8 |    78.7 |        87.1 |       69.2 |      86.1 |    64.3 |    69.5 |           25.6 |      84.8 |       70.8 |     72.6 |
| No format reward · vote of 5 |    91.5 |    78.5 |        88.2 |       70.2 |      87.7 |    65.1 |    69.7 |           43.8 |      88.9 |       71.1 |     75.5 |
| **Rubric-ARM**               |    89.4 |    79.6 |        85.7 |       70.8 |      86.1 |    65.9 |    69.2 |           41.9 |      89.4 |       69.8 | **74.8** |
| Rubric-ARM · vote of 5       |    90.3 |    80.7 |        87.4 |       72.0 |      87.7 |    67.1 |    69.1 |           46.2 |      90.3 |       71.1 |     76.2 |

</div>
</details>

With the full training recipe, the average rose from **70.1% for Rubric-RM to 74.8% for Rubric-ARM**. The size of the gain varied. On FollowBench it was 9.6 points, from 76.1 to 85.7. On IFBench pairs it was half a point, from 65.4 to 65.9. With five votes the overall comparison was **73.0% versus 76.2%**.

<details class="blog-details" markdown="1">
<summary>Preference accuracy across all ten evaluations</summary>

The [OpenRubrics results](https://arxiv.org/pdf/2510.07743#page=8) supply the 4B rows and the first prompted baseline. The [Rubric-ARM comparison](https://arxiv.org/pdf/2602.01511#page=9) supplies the remaining rows. We show the two runs of prompted Qwen3-8B separately. RB is [RewardBench](https://arxiv.org/abs/2403.13787), RB2 is [RewardBench 2](https://arxiv.org/abs/2506.01937), and RM Chat is the chat subset of [RM-Bench](https://arxiv.org/abs/2410.16184). A dash marks an unreported score. All entries are percentages.

<div class="blog-table" role="region" aria-label="Pairwise accuracy on ten benchmark splits" tabindex="0" markdown="1">

| Judge                            | RB Chat | RB Hard | FollowBench | PPE-IFEval | InfoBench | IFBench | RM Chat | RB2 Precise IF | RB2 Focus | HelpSteer3 |     Mean |
| :------------------------------- | ------: | ------: | ----------: | ---------: | --------: | ------: | ------: | -------------: | --------: | ---------: | -------: |
| Claude-3.5-Sonnet                |    96.4 |    74.0 |           – |       58.0 |         – |       – |    62.5 |           38.8 |      87.0 |          – |        – |
| Gemini-2.5-Flash                 |    95.0 |    83.3 |        86.0 |       75.0 |      85.6 |    69.3 |    78.5 |           57.5 |      84.1 |       70.6 |     78.5 |
| API (Rubric+Judge)               |    79.6 |    79.2 |        83.2 |       61.0 |      82.2 |    66.2 |    67.9 |           42.5 |      79.6 |       71.4 |     71.3 |
| API (direct Judge)               |    89.6 |    71.2 |        81.7 |       59.2 |      72.9 |    60.4 |    67.2 |           13.2 |      63.4 |       70.3 |     64.9 |
| RM-R1-14B (Qwen-2.5-Inst)        |    73.5 |    79.8 |        84.0 |       59.0 |      85.5 |    60.8 |    73.2 |           23.8 |      84.6 |       74.8 |     69.9 |
| RM-R1-14B (DeepSeek-Dist)        |    90.3 |    78.9 |        89.9 |       61.2 |      82.4 |    59.0 |    71.4 |           30.6 |      79.0 |       74.6 |     71.7 |
| RM-R1-32B (Qwen-2.5-Inst)        |    95.3 |    80.3 |        84.9 |       60.4 |      86.1 |    60.4 |    75.3 |           33.1 |      84.2 |       72.9 |     73.3 |
| RM-R1-32B (DeepSeek-Dist)        |    95.3 |    83.1 |        89.2 |       63.2 |      85.0 |    58.6 |    74.2 |           36.9 |      79.2 |       75.6 |     74.0 |
| RRM-32B                          |    94.7 |    81.1 |        85.7 |       60.2 |      84.4 |    60.8 |    73.9 |           34.4 |      83.6 |       75.4 |     73.4 |
| RM-R1-7B (Qwen-2.5-Inst)         |    83.0 |    70.0 |        56.3 |       55.2 |      71.3 |    55.2 |    64.2 |           20.6 |      76.2 |       65.2 |     61.7 |
| RM-R1-7B (DeepSeek-Dist)         |    85.3 |    67.3 |        69.7 |       51.0 |      70.3 |    56.5 |    62.2 |           13.8 |      55.4 |       62.6 |     59.4 |
| RRM-7B                           |    77.7 |    69.5 |        65.5 |       51.0 |      68.2 |    53.2 |    59.9 |           10.0 |      60.4 |       62.4 |     57.8 |
| JudgeLRM-7B                      |    92.1 |    56.1 |        79.8 |       46.0 |      62.7 |    47.5 |    55.4 |            9.4 |      29.1 |       60.2 |     53.8 |
| Qwen3-8B, prompted (OpenRubrics) |    74.2 |    64.2 |        71.3 |       57.0 |      74.3 |    59.5 |    63.9 |            8.1 |      44.0 |       60.8 |     57.7 |
| Rubric-RM-4B                     |    87.2 |    68.9 |        78.0 |       64.8 |      79.3 |    63.2 |    62.6 |           35.6 |      79.6 |       64.7 |     68.4 |
| Rubric-RM-4B · vote of 5         |    88.7 |    70.2 |        80.7 |       66.2 |      83.0 |    64.9 |    63.8 |           38.1 |      82.6 |       65.0 |     70.3 |
| Qwen3-8B, prompted (Rubric-ARM)  |    73.9 |    63.6 |        63.0 |       53.8 |      74.6 |    55.6 |    64.2 |           21.9 |      56.6 |       61.8 |     58.9 |
| **Rubric-RM-8B**                 |    88.2 |    74.1 |        76.1 |       67.0 |      80.8 |    65.4 |    65.7 |           34.4 |      82.2 |       67.0 | **70.1** |
| Rubric-RM-8B · vote of 5         |    89.9 |    75.4 |        81.5 |       70.8 |      83.8 |    67.1 |    67.0 |           40.0 |      86.5 |       67.5 |     73.0 |
| **Rubric-ARM-8B**                |    89.4 |    79.6 |        85.7 |       70.8 |      86.1 |    65.9 |    69.2 |           41.9 |      89.4 |       69.8 | **74.8** |
| Rubric-ARM-8B · vote of 5        |    90.3 |    80.7 |        87.4 |       72.0 |      87.7 |    67.1 |    69.1 |           46.2 |      90.3 |       71.1 |     76.2 |

</div>
</details>

We also [swapped the answers](https://arxiv.org/pdf/2602.01511#page=26) and asked how far the reported accuracies moved. Across six evaluations the average absolute difference between the two fixed orders fell from 2.47 points for Rubric-RM to 1.27 for Rubric-ARM. That matters when a preference becomes a training label. Swapping two drafts on the screen ought to leave the writer with the same lesson.

## Does a Better Judge Train a Better Policy?

Up to this point we have given the models drafts and asked them to choose. The test we cared about most was what would happen the next time a writer faced a blank page. For that experiment we started with **Qwen2.5-7B-Instruct** and used the judges to train it.

{:.no_toc}

### Learning from pairs of drafts

In [direct preference optimization (DPO)](https://arxiv.org/abs/2305.18290), the policy learns to favor a chosen answer over a rejected one. We let the policy generate two drafts of each answer. For Rubric-ARM we showed the judge both orders and kept the pair when it selected the same winner twice.

After one round, the policy writes differently. It might have learned to stay within a paragraph limit, leaving two compliant drafts that differ in how well they answer the question. We can sample fresh drafts from that updated policy and repeat the process. This is **iterative DPO**.

| Training                          |   IFEval | InfoBench |  IFBench |
| :-------------------------------- | -------: | --------: | -------: |
| Starting policy                   |     77.3 |      78.1 |     28.2 |
| DPO with Rubric-RM                |     79.5 |      83.0 |     33.7 |
| DPO with Rubric-ARM               |     80.4 |      83.7 |     35.0 |
| Iterative DPO with Rubric-RM      |     79.4 |      83.3 |     33.7 |
| **Iterative DPO with Rubric-ARM** | **80.8** |  **85.0** | **35.4** |

The IFBench column is worth a second look. When the models were choosing between existing answers, Rubric-ARM beat Rubric-RM by half a point on IFBench pairs. When we used them to label training data for one round of DPO, the policies they produced were **1.3 points apart** on IFBench. One number measures how often a judge picks the better draft. The other measures how often a writer follows a new instruction on its own.

<figure class="blog-figure blog-compact">
  <img
    src="{{ '/assets/img/blog/openrubrics-rubric-arm/iterative-dpo.png' | relative_url }}"
    width="1701"
    height="1926"
    alt="Across three rounds of iterative DPO, the aggregate rises. IFBench dips in round two, and IFEval peaks in round two."
    loading="lazy"
    data-zoomable
  >
  <figcaption><strong>Three rounds with Rubric-ARM.</strong> Round zero is the starting policy. The dashed line averages IFEval, IFBench, and AlpacaEval in this experiment. <a href="{{ '/assets/img/blog/openrubrics-rubric-arm/iterative-dpo.png' | relative_url }}">Full size</a></figcaption>
</figure>

The individual curves tell us something the average hides. IFBench dips in the second round and recovers in the third. IFEval peaks in round two. A team choosing a checkpoint for a particular task would have a reason to save each round.

<details class="blog-details" markdown="1">
<summary>All IFEval and InfoBench policy results</summary>

[Table 3](https://arxiv.org/pdf/2602.01511#page=10) reports strict and loose IFEval accuracy for complete prompts and individual instructions. The two values in parentheses are our reproductions using the official checkpoints and evaluation scripts.

<div class="blog-table" role="region" aria-label="Offline policy training results on instruction following" tabindex="0" markdown="1">

| Policy or training method    | Loose prompt | Strict prompt | Loose instruction | Strict instruction | IFEval mean |   InfoBench |
| :--------------------------- | -----------: | ------------: | ----------------: | -----------------: | ----------: | ----------: |
| GPT-4 (0314)                 |         79.3 |          76.9 |              85.4 |               83.6 |        81.3 |        87.3 |
| AutoIF (Dong et al., 2025)   |         56.9 |          47.1 |              67.0 |               57.6 |        57.2 |        80.6 |
| UltraIF (An et al., 2025)    |         75.4 |          71.3 |              83.0 |               79.4 |        77.3 |        80.7 |
| RAIF (Qin et al., 2025)      |            – |             – |                 – |                  – |        70.1 |        82.7 |
| Qwen2.5-7B-Instruct          |         75.0 |          72.5 |              81.8 |               79.9 |        77.3 | 78.1 (76.0) |
| SFT (Distilled)              |         66.8 |          64.1 |              75.3 |               72.8 |        69.8 |        72.5 |
| DPO (via Skywork)            |         75.7 |          68.0 |              83.2 |               78.5 |        76.0 |        82.0 |
| DPO (via ArmoRM)             |         73.8 |          70.2 |              81.7 |               78.3 |        76.0 |        83.5 |
| DPO (via Ultrafbk.)          |         71.5 |          69.1 |              79.9 |               77.7 |        74.6 |        80.0 |
| DPO (via AI Judge)           |         73.0 |          68.9 |              80.9 |               77.8 |        75.2 |        76.1 |
| DPO (via RLCF)               |         77.3 |          72.6 |              84.1 |               80.3 |        78.6 | 84.1 (81.5) |
| IterDPO (via RLCF)           |         78.2 |          74.3 |              84.5 |               81.1 |        79.5 |        81.8 |
| DPO (via Rubric-RM)          |         78.2 |          73.9 |              84.5 |               81.2 |        79.5 |        83.0 |
| IterDPO (via Rubric-RM)      |         77.6 |          74.1 |              84.3 |               81.7 |        79.4 |        83.3 |
| DPO (via Rubric-ARM)         |         78.7 |          76.0 |              84.7 |               82.5 |        80.4 |        83.7 |
| **IterDPO (via Rubric-ARM)** |         79.3 |          75.1 |              86.0 |               82.9 |        80.8 |    **85.0** |

</div>
</details>

{:.no_toc}

### When several answers could be good

The first user wanted a memorable character. A policy could learn to produce exactly one paragraph and still write a dull one. We wanted to know whether the judge could help with the writing itself.

On **WritingPreferenceBench**, which asks the judge to choose between pieces of writing, the overall score rose from 60.3 for Rubric-RM to 63.2 for Rubric-ARM. The two judges tied on scripts and role play. On functional writing the gap was 9.5 points.

<details class="blog-details" markdown="1">
<summary>How often do the judges agree with readers across eight kinds of writing?</summary>

[WritingPreferenceBench results](https://arxiv.org/pdf/2602.01511#page=25) give preference accuracy by genre. The final column uses the aggregate reported by the benchmark.

<div class="blog-table" role="region" aria-label="WritingPreferenceBench judge comparison" tabindex="0" markdown="1">

| Judge                  | Functional | Promotional | Nonfiction | Fiction | Humor | Poetry | Script | Role play |  Overall |
| :--------------------- | ---------: | ----------: | ---------: | ------: | ----: | -----: | -----: | --------: | -------: |
| Claude-4-Opus-thinking |       65.7 |        64.3 |       64.1 |    60.1 |  54.2 |   64.0 |   43.5 |      51.7 |     61.0 |
| OpenAI-o4-mini         |       58.3 |        58.6 |       60.9 |    55.5 |  53.2 |   68.0 |   30.4 |      55.2 |     56.6 |
| Gemini-2.5-Flash       |       59.1 |        57.7 |       62.5 |    59.8 |  52.2 |   56.0 |   34.8 |      51.7 |     57.5 |
| Skywork-Llama-3.1-8B   |       53.6 |        56.3 |       60.6 |    49.0 |  52.2 |   56.0 |   65.2 |      41.4 |     53.1 |
| Skywork-Gemma-2-27B    |       49.0 |        53.9 |       59.6 |    33.9 |  55.1 |   36.0 |   21.7 |      51.7 |     46.8 |
| RM-R1-DeepSeek-Qwen-7B |       62.5 |        55.1 |       59.2 |    55.4 |  58.0 |   56.0 |   65.2 |      41.4 |     57.4 |
| RM-R1-Qwen2.5-7B       |       67.0 |        57.2 |       53.9 |    60.0 |  54.6 |   72.0 |   47.8 |      65.5 |     59.8 |
| RRM-7B                 |       50.0 |        35.3 |       50.0 |    49.5 |  38.5 |   36.4 |   45.5 |      53.8 |     44.7 |
| **Rubric-RM**          |       58.3 |        58.5 |       57.9 |    58.3 |  58.0 |   76.0 |   47.8 |      55.2 | **60.3** |
| **Rubric-ARM**         |       67.8 |        63.1 |       65.8 |    60.9 |  61.0 |   80.0 |   47.8 |      55.2 | **63.2** |

</div>
</details>

We then evaluated the policy's own prose on **Creative Writing Benchmark v3**. The starting policy scored 37.4. One round of DPO brought it to 37.5 with Rubric-RM and 39.0 with Rubric-ARM. After iterative DPO the scores were 38.8 and 39.3.

<details class="blog-details" markdown="1">
<summary>IFBench and Creative Writing Benchmark v3 comparisons</summary>

The [two bar charts](https://arxiv.org/pdf/2602.01511#page=12) use different baseline sets. A dash means that the corresponding chart omits that method.

<div class="blog-table" role="region" aria-label="IFBench and creative writing scores after policy training" tabindex="0" markdown="1">

| Policy or training method | IFBench | Creative Writing v3 |
| :------------------------ | ------: | ------------------: |
| Qwen2.5-7B-Instruct       |    28.2 |                37.4 |
| RLMT (DPO)                |    22.8 |                   – |
| RLMT (PPO)                |    22.4 |                   – |
| RLCF (DPO)                |    28.2 |                   – |
| RaR                       |       – |                38.8 |
| Rubric-based RL-S         |       – |                38.3 |
| RuscaRL                   |       – |                38.6 |
| Rubric-RM (DPO)           |    33.7 |                37.5 |
| Rubric-ARM (DPO)          |    35.0 |                39.0 |
| RLCF (IterDPO)            |    32.0 |                   – |
| Rubric-RM (IterDPO)       |    33.7 |                38.8 |
| **Rubric-ARM (IterDPO)**  |    35.4 |            **39.3** |

</div>
</details>

For everyday requests, [WildBench](https://arxiv.org/abs/2406.04770) gave us a broader range of tasks. The starting policy scored 48.7 overall. Iterative DPO reached 54.0 with Rubric-RM and **55.7** with Rubric-ARM. The latter policy also reached **58.9** on style-controlled [Arena-Hard](https://arxiv.org/abs/2406.11939) and **44.0** on length-controlled [AlpacaEval](https://github.com/tatsu-lab/alpaca_eval). Both evaluations try to separate a preference for the content from a preference for the way the answer looks.

<details class="blog-details" markdown="1">
<summary>Arena-Hard and AlpacaEval with and without controls</summary>

[Table 4](https://arxiv.org/pdf/2602.01511#page=11) includes both the original evaluations and versions that control for style on Arena-Hard and length on AlpacaEval. The final column gives the reported mean across the four columns.

<div class="blog-table" role="region" aria-label="Preference alignment with style and length controls" tabindex="0" markdown="1">

| Policy or training method    | Arena vanilla | Arena style control | Alpaca vanilla | Alpaca length control |     Mean |
| :--------------------------- | ------------: | ------------------: | -------------: | --------------------: | -------: |
| GPT-4 (0314)                 |          50.0 |                50.0 |           22.1 |                  35.3 |     39.4 |
| UltraIF (An et al., 2025)    |          31.4 |                   – |              – |                     – |        – |
| Qwen2.5-7B-Instruct          |          51.3 |                42.8 |           33.5 |                  36.2 |     41.0 |
| SFT (Distilled)              |          32.6 |                29.2 |           36.1 |                  33.3 |     32.8 |
| DPO (via Skywork)            |          55.1 |                50.3 |           44.8 |                  41.5 |     47.9 |
| DPO (via ArmoRM)             |          50.8 |                46.4 |           37.6 |                  38.1 |     43.2 |
| DPO (via Ultrafbk.)          |          52.8 |                47.9 |           33.7 |                  38.7 |     43.3 |
| DPO (via AI Judge)           |          51.0 |                44.4 |           28.8 |                  33.4 |     39.4 |
| DPO (via RLCF)               |          54.6 |                48.4 |           36.2 |                  37.1 |     44.1 |
| IterDPO (via RLCF)           |          51.1 |                54.6 |           38.9 |                  39.2 |     46.0 |
| DPO (via Rubric-RM)          |          52.9 |                53.1 |           47.0 |                  41.3 |     48.6 |
| IterDPO (via Rubric-RM)      |          56.3 |                56.7 |           50.1 |                  42.0 |     51.3 |
| RL (via OnlineRubrics)       |          56.5 |                   – |           55.0 |                  30.4 |        – |
| DPO (via Rubric-ARM)         |          57.8 |                59.5 |           47.1 |                  42.5 |     51.7 |
| **IterDPO (via Rubric-ARM)** |          58.8 |                58.9 |           52.0 |                  44.0 | **53.4** |

</div>
</details>

<details class="blog-details" markdown="1">
<summary>WildBench scores by task</summary>

The final column gives the overall WildBench score from [Table 5](https://arxiv.org/pdf/2602.01511#page=12). The other columns show five individual categories.

<div class="blog-table" role="region" aria-label="WildBench categories and overall policy scores" tabindex="0" markdown="1">

| Policy or training method    | Creative | Planning | Math | Info seeking | Coding |  Overall |
| :--------------------------- | -------: | -------: | ---: | -----------: | -----: | -------: |
| Claude-3.5-Sonnet (20240620) |     55.6 |     55.6 | 50.2 |         55.5 |   56.5 |     54.7 |
| GPT-4-turbo (20240409)       |     58.7 |     56.2 | 51.0 |         57.2 |   55.1 |     55.2 |
| GPT-4o-mini (20240718)       |     60.1 |     58.2 | 54.0 |         57.4 |   57.2 |     57.1 |
| Qwen2.5-7B-Instruct          |     50.1 |     51.8 | 47.1 |         50.7 |   45.0 |     48.7 |
| DRIFT                        |     52.5 |     53.2 | 50.6 |         52.4 |   50.3 |     51.7 |
| SPIN                         |     43.3 |     45.5 | 41.6 |         46.3 |   39.1 |     42.9 |
| IterDPO (via OpenAssistant)  |     46.8 |     48.6 | 44.5 |         48.0 |   44.3 |     46.3 |
| DPO (via RLCF)               |     51.4 |     52.7 | 49.0 |         51.3 |   48.8 |     50.5 |
| IterDPO (via RLCF)           |     51.9 |     52.6 | 47.8 |         51.4 |   46.5 |     49.7 |
| DPO (via Rubric-RM)          |     54.8 |     55.5 | 51.5 |         54.1 |   52.9 |     53.6 |
| IterDPO (via Rubric-RM)      |     57.0 |     56.2 | 50.6 |         54.9 |   52.8 |     54.0 |
| DPO (via Rubric-ARM)         |     55.2 |     55.6 | 49.5 |         56.0 |   53.1 |     53.7 |
| **IterDPO (via Rubric-ARM)** |     57.3 |     57.2 | 53.3 |         56.2 |   55.2 | **55.7** |

</div>
</details>

We ran a separate experiment in [OpenRubrics](https://arxiv.org/pdf/2510.07743#page=11) to see what happens when the criteria require domain knowledge. We trained the two 8B models on the science portion of the data. On [HealthBench](https://openai.com/index/healthbench/), the prompted judge scored 51.8, the specialized Rubric-RM judge scored 68.3, and voting brought it to 72.9. For the **answering policy**, the starting score was 21.6. DPO with ArmoRM brought it to 22.5, RM-R1 to 22.7, and the science-trained Rubric-RM to **23.8**.

{:.no_toc}

### Giving a single draft a reward

Online GRPO needs a reward for each answer the policy samples. Our judge takes two answers. Where does the second one come from?

We ask the current policy to answer once using greedy decoding. That gives us a reference answer for this prompt. Each sampled draft competes against the reference twice under the same rubric, once in each position. Its reward is the fraction of those comparisons it wins.

| Draft shown first | Draft shown second | Reward |
| :---------------- | :----------------- | -----: |
| Wins              | Wins               |      1 |
| Wins              | Loses              |    0.5 |
| Loses             | Wins               |    0.5 |
| Loses             | Loses              |      0 |

A judge that always picks the first answer would give every draft 0.5. Within that group, the policy would get no signal to favor one draft over another. A draft that beats the reference in both positions gets twice the reward of one that wins only when shown first.

In this experiment the policy's [average score](https://arxiv.org/pdf/2602.01511#page=13) went from **46.8** before training to **52.3** with [RM-R1](https://arxiv.org/abs/2505.02387) and **55.4** with Rubric-ARM. Strict prompt accuracy on [IFEval](https://arxiv.org/abs/2311.07911) rose from 72.5 to 76.2 with Rubric-ARM. This time GRPO was updating the writer. The rubric generator and the judge stayed fixed.

<details class="blog-details" markdown="1">
<summary>Online GRPO results for the same starting policy</summary>

[Table 6](https://arxiv.org/pdf/2602.01511#page=13) reports all four IFEval accuracies, IFBench, and two versions of AlpacaEval. We keep the paper's aggregate for this experiment.

<div class="blog-table" role="region" aria-label="Online policy training using two pairwise rewards" tabindex="0" markdown="1">

| Policy                | Loose prompt | Strict prompt | Loose instruction | Strict instruction | IFBench | Alpaca vanilla | Alpaca length control |     Mean |
| :-------------------- | -----------: | ------------: | ----------------: | -----------------: | ------: | -------------: | --------------------: | -------: |
| Qwen2.5-7B-Instruct   |         75.0 |          72.5 |              81.8 |               79.9 |    28.2 |           33.5 |                  36.2 |     46.8 |
| GRPO (RM-R1)          |         76.7 |          73.6 |              83.2 |               80.2 |    30.6 |           53.2 |                  42.7 |     52.3 |
| **GRPO (Rubric-ARM)** |         79.3 |          76.2 |              85.3 |               83.0 |    34.8 |           56.2 |                  44.8 | **55.4** |

</div>
</details>

Running the comparison twice makes the cost of a verdict particularly relevant. In the [Rubric-ARM timing experiment](https://arxiv.org/pdf/2602.01511#page=13), scoring **100 RewardBench 2 prompts** with vLLM took **105.12 seconds for Rubric-RM** and **33.50 seconds for Rubric-ARM**. Rubric-ARM finished the batch in about a third of the time. One difference we saw in its output was a tendency to write shorter lists of criteria.

{:.no_toc}

### Back to the two paragraphs

For the Nextcloud request, Rubric-ARM wrote eight criteria where Rubric-RM had written twelve. It grouped the definition, benefits, and comparison into one requirement. The paragraph count and the exact keywords still had lines of their own.

This time the judge counted two paragraphs in A. It also noticed something easy to miss in B. The word `open` appeared, but the requested term `open-source` was missing. It [picked A](https://arxiv.org/pdf/2602.01511#page=27).

In the character sketch, the paragraph limit settled the comparison. In the Nextcloud example, both answers met it. The judge needed to keep reading.

Now imagine a third writer trying to capture the nervous passenger from the beginning.

> “Does the plane always make that sound?” she asked for the third time.

The boarding pass is gone. The question we drew from the first two sketches still works. _Does a concrete detail let the reader infer something about the character?_

Writing a rubric that still works on this new answer is the challenge behind OpenRubrics. Teaching a judge to notice what “for the third time” tells us, and letting that judgment improve the next rubric, is the idea behind Rubric-ARM.

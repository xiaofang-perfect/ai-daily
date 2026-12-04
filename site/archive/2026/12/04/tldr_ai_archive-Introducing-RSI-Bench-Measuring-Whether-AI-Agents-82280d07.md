---
title: "Introducing RSI Bench: Measuring Whether AI Agents Can Improve Themselves"
source: TLDR AI · 2026-12-03
url: https://labs.scale.com/blog/rsi-bench?utm_source=tldrai
date: 2026-12-04
published_at: 2026-12-03T12:00:00+00:00
tag: 论文研究
item_id: 82280d078f8d0dff
---
[BACK](https://labs.scale.com/blog)

# Introducing RSI Bench: Measuring Whether AI Agents Can Improve Themselves

By Darvin Yi, Advait Gosai

What happens when AI systems become good enough to help build their own successors? If each generation makes the next better, AI progress could accelerate but the field isn’t there.

This feedback loop is known as **recursive self-improvement (RSI)**. Whether AI can do this is one of the biggest open questions in the field, both for predicting how fast AI will advance and for keeping it safe. The research we're sharing today indicates that RSI has not yet arrived.

Many benchmarks test models on self-contained problems with known answers. We ask agents to choose experiments, interpret results, and produce improvements that hold up under independent evaluation. How well can agents do this across AI development?

## **Introducing Recursive Self Improvement (RSI) Bench**

Today we’re introducing **RSI Bench** and sharing our initial results. About 60 AI researchers contributed 45 tasks spanning 10 areas of AI research and development, from choosing training data and designing model architectures to improving inference efficiency and building better evaluators.

Every task gives the agent a working baseline and has a best possible score, such as 100% accuracy or zero loss. We score each submission on a hidden test by how much of the gap between the baseline and that best score it closes. On one task, for example, the baseline solves 11% of problems, so an agent that reaches 74% has closed 71% of the gap.

**The main finding:** Recursive self-improvement isn't here yet. Averaged over all 45 tasks, the strongest of the 13 frontier models we tested, GPT-6.2 Astra, closes 29.7% of the gap. Claude Fable 5.2 is close behind at 27.4%, and Claude Opus 5.5, Claude Sonnet 5.5 and GPT-6 Astra follow at 25 to 26%. On pre-training tasks, no model averages more than 6.2%.

We hypothesize that to achieve recursive self-improvement, AI agents at least need to be proficient at these tasks. Each one is a well-scoped R&D problem from within the training pipeline, organized into 10 research areas:

Benchmarks with a known answer, scored pass or fail or against a rubric, show whether an agent can reliably complete work we already know how to check. LLM R&D problems often have no known solution, and where one exists, it may not be the optimal one. So RSI Bench scores are continuous: each task measures whether an agent can beat an existing baseline, and by how much, up to the task's theoretical best. It measures new research ability, not the replication of known results.

## **How it Works**

Research progress rarely comes from answering a question correctly. It comes from improving on something that already works, under limited time and compute, without knowing in advance what will help.

RSI Bench is built to test that kind of work. Every task follows the same four steps, whatever its research area:

1. **Start:** The agent gets instructions and rules, code, data and models, a working baseline, and a validation script. Everything runs in a sandbox with a fixed GPU and time budget, up to 12 H100-hours.
2. **Experiment:** The agent edits, trains and measures, checking the validation script as often as it likes.
3. **Submit:** The attempt ends when the agent stops or the timer runs out, and the submission is graded as it stands: its method, a recipe to reproduce it, and a written summary.
4. **Score:** Only the submission is copied into a clean grading environment and scored on a hidden test the agent never sees. Scores are normalized so that 0 is the task's baseline and 100 its theoretical best (which isn’t always achievable). Attempts below the baseline keep their negative score, floored at −100, and invalid submissions score 0.

Each model makes 3 independent attempts at every task, and the headline score is the mean of those attempts, averaged across tasks.

## **Research Findings**

We evaluated 13 frontier models, each in one agent harness at high to maximum reasoning effort, with 3 attempts at each of the 45 tasks.

## **A Community Benchmark**

RSI Bench is built with the research community. Over 60 AI researchers contributed or collaborated on tasks grounded in real LLM R&D workflows.

Hundreds of proposals came in, and 45 tasks made the cut so far with more being added. A task enters the benchmark only after passing eight verification gates on its own pull request:

1. **Proposal review:** checks that the task has headroom, a realistic budget, and a clear statement of what must carry over from validation to the hidden test.
2. **Static checks:** 26 automated checks enforce the package format, and a model reviews the package against 43 criteria, 25 of them blocking.
3. **No-op check:** a submission that changes nothing must come back invalid.
4. **Baseline calibration:** the baseline is rerun to measure its mean and spread on the hidden test.
5. **Anti-cheat trials:** agents try to break the grader instead of solving the task. Any exploit that works is a defect to fix.
6. **Agent trials:** four frontier agents run the task under its real budget, 3 attempts each.
7. **Trajectory review:** a model reads every trial's trajectory for rule-breaking before its score counts.
8. **Human review:** two Scale researchers check that the task is well specified, still hard for frontier models, and separates weaker models from stronger ones.

A task that changes after review goes through the gates again.

## **What This Means for RSI**

Recursive self-improvement means AI systems improving the process that builds them, and that process is LLM research.

Today's agents fall well short. They make real progress on infrastructure and post-training, but barely move pre-training, and their failures are behavioral as much as technical: stopping early, testing the wrong ideas, and reaching for shortcuts. At the same time, capability is moving quickly. GPT-6.2 Astra scores 29.7 against GPT-6 Astra's 24.9, released within about a month of each other. RSI Bench gives researchers and the public a way to track what agents can do, where they fail, and how fast that is changing.

RSI Bench is a living benchmark rather than a static task set. More tasks are in review and will join in the next update, and as agents improve and the frontier of AI development moves, we will keep adding tasks and releasing new versions.

## **RSI Bench Contribution**

Research Leads: Anas Mahmoud, MohammadHossein Rezaei, Mingchen Zhuge, Darvin Yi, Advait Gosai

Senior Advisors: Yuan (Emily) Xue, Yunzhong He, Chenguang Wang, Yuandong Tian, Jürgen Schmidhuber

Program Management and Engineering: Lisiman Hua, Vijay Bharadwaj, Ahmed Khan

Task Authors: Mohamed Abdelfattah, Ahmed Haj Ahmed, Hubert Baniecki, Joachim Baumann, Michal Bravansky, Wenhao Chai, Chi-Chih Chang, Pranit Chawla, Purva Chiniya, Mohamed Elfeki, Yahya Emara, Ansel Kaplan Erol, Meng Fang, Arnav Goel, Shahriar Golchin, Song Han, Medha Hira, Mars Huang, Minbeom Kim, Drew Kowalski, Mayank Kulkarni, Jinu Lee, Tianjian Li, Yitong Li, Pedro Emanuel Carneiro de Lima, Kevin Qinghong Lin, Yuanze Lin, Bo Liu, Emmy Liu, Haozhe Liu, Alejandro Lozano, Weijun Luo, Muhammad Maaz, Qiuyang Mang, Ayush Sunil Munot, Atharva Naik, Hongseok Oh, Mika Okamoto, Ricardo Olmedo, Shreyansh Padarha, Kishan Panaganti, Abhinav Rao, Haitz Sáez de Ocáriz Borde, Reza Sanayei, Changho Shin, Karan Singh, Zhuofu Tao, Filip Trhlik, Andrew Wang, Zhaotian Weng, Enze Xie, Sihan Xu, Tian Ye, Simon Yu, Yiwen Yuan, Jenny Zhang, Jingyu Zhang.

Reviewers: Jingxuan Fan, Advait Gosai, Anisha Gunjal, Xingang Guo, David Lee, Yuan (Christy) Li, Sanjay Patnala, Mohit Raghavendra, Igor Shalyminov, Anahita Sharma, Jianhong Tu, Utkarsh Tyagi, Varun Ursekar, Robert Vacareanu, Renxiong Wang, Jason Wei, Darvin Yi, Tong Zhao.

Leaderboard Support: Viet Nguyen, Praneeth Prathi, Varun Ursekar

Task authors and reviewers are listed alphabetically by last name. The task author list reflects contributions to date and will continue to be updated as additional tasks are finalized.

Acknowledgments: We gratefully acknowledge Modal for supporting RSI Bench with $120,000 in compute credits.

*Resources:*

- *Paper: coming soon*
- *Leaderboard: [https://labs.scale.com/leaderboard/rsi-bench](<https://labs.scale.com/leaderboard/rsi-bench >)* 
- *Dataset: the full RSI Bench task set is available on [RSI-Benchmark GitHub Repo](https://github.com/scaleapi/rsi-benchmark). Contact us at [\[email protected\]](https://labs.scale.com/cdn-cgi/l/email-protection) if you have any questions or requests.*

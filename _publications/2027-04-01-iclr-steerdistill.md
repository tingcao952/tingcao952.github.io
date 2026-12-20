---
title: "SteerDistill: Quantizing LLM Agents via Closed-Loop Teacher Steering"
collection: publications
category: conferences
permalink: /publication/2027-01-01-iclr-steerdistill
excerpt: >-
  Low-bit quantization reduces the inference cost of LLM agents but can compromise task success. Examining failed rollouts, we find that quantized agents overlook task requirements or environmental conditions, producing environment transitions that diverge from successful full-precision references. Correcting these behavioral divergences remains difficult: offline data may miss the student’s failure contexts, while its own rollouts may provide few correct responses in those contexts. We introduce SteerDistill, a quantization-aware distillation method in which a full-precision teacher guides the student to revise failed responses and iteratively refines its guidance using feedback from student execution. This closed-loop teacher steering produces locally verified behavioral corrections. We internalize these corrections by training the student without guidance to match the steered student’s predictions at corrected turns and the full-precision teacher’s at other turns, enabling unassisted inference. Across five agentic benchmarks and three models, SteerDistill exceeds the strongest quantized baseline by 1.67–2.18 points in average score under W4A16 and stays within one point of BF16. On τ²-Bench, starting from the same task-trained Qwen3-8B checkpoint, SteerDistill outperforms QeRL by 1.84 percentage points in success rate using 67% fewer GPU hours for low-bit training. Its successful trajectories are also shorter than those of the quantized baselines.
date: 2027-01-01
venue: 'International Conference on Learning Representations (ICLR)'
citation: 'Genming Cui, Xiangyu Li, Zixu Hao, Xin Ding, Yunxin Liu, Ting Cao. (2027). "SteerDistill: Quantizing LLM Agents via Closed-Loop Teacher Steering." <i>ICLR</i>.'
---
[Project page](https://air-embodied-brain.github.io/SteerDistill/)

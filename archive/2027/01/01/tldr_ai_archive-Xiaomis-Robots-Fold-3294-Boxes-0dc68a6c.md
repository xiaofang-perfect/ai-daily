---
title: "Xiaomi's Robots Fold 3,294 Boxes"
source: TLDR AI · 2026-12-31
url: https://github.com/XiaomiRobotics/Xiaomi-Robotics-2?utm_source=tldrai
date: 2027-01-01
published_at: 2026-12-31T12:00:00+00:00
tag: 工具开源
item_id: 0dc68a6ca852037b
---
**A Generalist Robot Foundation Model for the Real World**





**Xiaomi-Robotics-2 (XR-2)** is a generalist robot foundation model for the real world. It is able to **handle a wider range of tasks out of the box in novel environments**, **learn complex new tasks efficiently**, and **operate reliably for extended periods in the real world** — from factory lines to homes.

- **🌍 Out of the box in open-world environments.** With a single set of weights and no fine-tuning, XR-2 follows open-ended language instructions to complete **more than 200 tasks** in novel environments, including deformable objects, articulated objects and tools. In seven unseen real-world tasks — at random locations in offices, homes and everyday settings — it retrieved a finished part from a 3D printer, pushed a cart, turned on a faucet, combed a person's hair, used an electric kettle, mopped the floor and picked up a parcel, even though the training data contained no robot operating a 3D printer. This capability marks a major advance over Xiaomi-Robotics-1 (XR-1).
- **⚡ Efficient adaptation to complex new tasks.** With the same fine-tuning data (less than 2 hours on average), XR-2 achieves more than 2× the average success rate of Xiaomi-Robotics-1 and π0.5 across six manipulation tasks — box closing, clothes unflipping, phone packing, rice scooping, waste cleanup and toolbox packing — and matches their performance with 5 times as much data (less than 10 hours on average).
- **🏭 Entering the real world.** At the Xiaomi EV Super Factory's box-folding station, two robots running XR-2 autonomously folded **3,294 boxes** in **20 hours**. At home, with LLM task planning, XR-2 enabled a robot to complete laundry loading and storage over **more than 25 minutes** without human intervention.
- **🧩 Compositional generalization.** XR-2 transfers skills learned from different robot platforms and combines them across different tasks to tackle open-ended tasks in novel open-world environments.

- **\[2026-12-30\]** 📝 Released the Xiaomi-Robotics-2 [technical blog](https://robotics.xiaomi.com/xiaomi-robotics-2.html). We plan to open-source the model and offer API services in the near future.

Use this BibTeX entry to cite Xiaomi-Robotics-2:

```
@article{xiaomi2026robotics2,
  title = {Xiaomi-Robotics-2: A Generalist Robot Foundation Model for the Real World},
  author = {Xiaomi Robotics},
  year = {2026},
  url = {https://robotics.xiaomi.com/xiaomi-robotics-2.html}
}
```
This repository is licensed under the [Apache License 2.0](https://github.com/XiaomiRobotics/Xiaomi-Robotics-2/blob/main/LICENSE).

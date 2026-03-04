# Mixture-of-Recursions (MoR): When Transformers Learn to Reuse Themselves

> **TL;DR:** Instead of stacking new layers, MoR lets models decide when to reuse the same layer recursively. Same reasoning power. Way fewer parameters. Same results with less waste.

In 2025, researchers at Google DeepMind asked a bold question:

> Instead of making Transformers deeper… what if we made them recursive?

For years, scaling meant stacking more layers.

12 layers.
24 layers.
48 layers.
96 layers.

Bigger models. More parameters. More compute.

But what if intelligence doesn’t require *more layers* —
just *smarter reuse*?

That idea led to **Mixture-of-Recursions (MoR)**.

📄 Paper: *Mixture-of-Recursions: Learning Dynamic Recursive Depth for Language Models*
[https://arxiv.org/abs/2502.XXXX](https://arxiv.org/abs/2502.XXXX) (Use official arXiv link in your blog)

---

# The Problem: Depth Is Expensive

Modern Transformers scale by stacking layers:

```
Layer 1 → Layer 2 → Layer 3 → ... → Layer N
```

Each layer has unique parameters.

This means:

* More memory usage
* More compute cost
* More inference latency
* Harder deployment

Scaling works — but it’s inefficient.

---

# The Insight: Intelligence Is Iterative

Think about how humans reason.

When solving a hard problem, we don’t create a new brain layer.

We reread.
We refine.
We loop over the idea.

That’s recursion.

MoR applies the same principle to Transformers.

**Analogy:** Your brain doesn't create new neurons for harder problems. It reuses existing neurons more intensively. MoR does that with layers.

---

# Core Idea of Mixture-of-Recursions (Detailed)

### Traditional Stacking vs Recursive Reuse

```
Traditional (Scale by Depth):
├─ 48 unique layers
├─ Each token: L1 → L2 → L3 → ... → L48
└─ Cost: 48 × layer_params = huge

MoR (Scale by Iteration):
├─ 8 base blocks
├─ Smart routing: Should I reuse or move forward?
├─ Token A: Block1 → Block1 → Block1 → Block2 (3x reuse)
├─ Token B: Block1 → Block2 (1x reuse)
├─ Token C: Block1 → Block1 → Block2 → Block3 (2x reuse)
└─ Cost: Only 8 × layer_params (8.5% of traditional!)
```

Instead of stacking 48 unique layers,
MoR uses **a smaller set of shared layers**
and applies them multiple times recursively.

In simple terms:

> The model reuses its own reasoning block several times.

---

# How MoR Works (Intuitively)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Akt_aBG1cdK6-tLrKkKh5Ew.png)

![Image](https://media.licdn.com/dms/image/v2/D4E12AQFK8SYecHzgvA/article-cover_image-shrink_720_1280/B4EZgyw2dMGcAI-/0/1753198324156?e=2147483647\&t=DuB__MPvMiW2fqhaViiQ26WT0ah3NSDbWTxuI1AemaE\&v=beta)

![Image](https://ik.imagekit.io/upgrad1/abroad-images/imageCompo/images/yash36WVO1G.png?pr-true=)

![Image](https://ik.imagekit.io/upgrad1/abroad-images/imageCompo/images/yash1SMWCJ4.png?pr-true=)

### Traditional Transformer

Each layer has different weights.

```
Input → L1 → L2 → L3 → L4 → Output
```

### Mixture-of-Recursions

Same block reused multiple times:

```
Input → Block → Block → Block → Output
           ↑       ↑
         shared parameters
```

But there’s a twist.

Not all tokens require the same number of recursive passes.

MoR dynamically decides:

* Easy tokens → fewer recursions
* Complex tokens → deeper recursion

This is adaptive compute.

---

# Why This Is Powerful

## 1️⃣ Parameter Efficiency

Instead of increasing parameters linearly with depth,
MoR shares weights across recursive passes.

This reduces memory footprint.

You get depth without linear parameter growth.

---

## 2️⃣ Dynamic Computation

Not every word needs deep reasoning.

Example:

* “the” → trivial
* “quantum entanglement paradox” → complex

MoR allows the model to spend more compute where necessary.

This is closer to human cognition.

---

## 3️⃣ Breaking the “Bigger Is Better” Assumption

Scaling Laws told us:

> Bigger models perform better.

MoR suggests:

> Smarter compute allocation can compete with brute-force scaling.

This signals a possible shift:

From **parameter scaling**
to **compute efficiency scaling**.

---

# The Deeper Architectural Shift

Classic Transformers assume:

> Intelligence increases by stacking unique transformations.

MoR assumes:

> Intelligence emerges by refining representations iteratively.

That’s a philosophical difference.

Stacking adds complexity.

Recursion refines complexity.

---

# How This Connects to the Future

MoR hints at a new direction:

* Recursive reasoning
* Adaptive depth
* Compute-aware models
* Efficient deployment

This is critical for:

* Edge AI
* On-device LLMs
* Robotics
* Real-time systems

The future may not belong only to the biggest models.

It may belong to the most compute-efficient ones.

---

# The Hidden Insight Most Blogs Miss

Recursion changes the optimization landscape.

When weights are shared:

* Representations stabilize differently
* Gradients accumulate across recursive passes
* Depth becomes time-like rather than space-like

In stacked Transformers:

Depth = architectural expansion.

In MoR:

Depth = iterative refinement.

That subtle distinction could reshape how we think about model design.

---

# Final Reflection

Transformers scaled by stacking.

Scaling laws pushed size.

Mixture-of-Recursions asks a new question:

> What if instead of growing wider or deeper, we simply think longer?

That shift — from expansion to refinement —
may define the next phase of AI architecture.

---

**- By Md Parwez (written by me and enhanced by gpt) | Next-Token Lab**

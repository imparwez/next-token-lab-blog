# Attention Mechanism: The Idea That Replaced RNNs and LSTMs

> **TL;DR:** Attention computes direct relationships between all words, enabling parallel processing on GPUs and eliminating the vanishing gradient problem. This is the core innovation that made modern AI possible.

If Transformers are the engine of modern AI,
**attention** is the combustion principle.

But to understand why attention changed everything, we need to understand why **RNNs and LSTMs were not enough.**

---

## The Original Assumption: Language Is Sequential

Early deep learning models assumed:

> If text is written left → right, it must be understood left → right.

This led to **Recurrent Neural Networks (RNNs)**.

At time step ( t ):

[
h_t = f(W_h h_{t-1} + W_x x_t)
]

Each word updates a hidden state.
That hidden state carries memory forward.

Simple. Elegant. Logical.

And deeply flawed.

---

## Where RNNs Break

Imagine this sentence:

> “The flight that departed from Delhi after a heavy storm was delayed.”

To predict **“delayed”**, the model must remember **“flight”**,
not **“storm”**.

### 🔄 The Sequential Processing Problem

In an RNN, information must travel like this:

```
[flight] 
   ↓ (memory fades)
[flight→that]
   ↓ (weaker)
[fading→departed]
   ↓
[almost lost→from]
   ↓
[..→Delhi]
   ↓
[→after]
   ↓
[→heavy]
   ↓
[→storm]
   ↓
[??→was]
   ↓
[FORGOTTEN→delayed]
```

The memory of "flight" must survive 8 transformations.

During training, gradients multiply by values `<1`:
- After 8 steps: `0.9^8 ≈ 0.43` (43% signal)
- After 20 steps: `0.9^20 ≈ 0.12` (12% signal)
- After 50 steps: `0.9^50 ≈ 0.005` (nearly ZERO)

This is the **vanishing gradient problem**.

Long-range relationships dissolve.

RNNs forget what matters most.

**Analogy:** Like a game of telephone through a 50-person line. The original message gets corrupted at each hop. By the end, nobody remembers.

---

## LSTM: The First Attempt to Fix Memory

LSTMs introduced gates:

* Forget gate
* Input gate
* Output gate

They learned when to remember and when to forget.

It was a breakthrough.

But the core limitation remained:

> Information still flows sequentially.

Even in LSTM:

To connect word 1 and word 100,
information must pass through 98 steps.

That’s inefficient.

Language isn’t a pipeline.

It’s a network.

---

## The Real Problem: The Bottleneck

RNN and LSTM compress everything into a **single hidden state vector**.

All past context → one fixed-size memory.

That’s like summarizing an entire book into one paragraph at every step.

No matter how smart the gates are,
the structure itself limits memory capacity.

The issue wasn’t just gradients.

It was architecture.

---

# The Shift: Attention

Attention asked a radical question:

> Why force words to pass messages through neighbors?

What if every word could directly look at every other word?

---

## How Attention Works (Intuitively)

Each word creates three vectors:

* **Query (Q)** – What am I looking for?
* **Key (K)** – What do I contain?
* **Value (V)** – What information do I provide?

Then we compute:

[
Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
]

### Breaking Down The Attention Formula

**Step 1: Calculate Similarity Scores**
```
scores = Q @ K.T  
```
Each word's query compares against all keys. Result: a matrix of "relevance scores".

**Step 2: Scale Down (Prevent Extreme Values)**
```
scores = scores / sqrt(d_k)
```
Without scaling, dot products get huge, making softmax collapse to nearly 0/1. Scaling keeps gradients healthy.

**Step 3: Convert to Probabilities**
```
weights = softmax(scores)
        ↓
[0.1, 0.7, 0.1, 0.05, 0.05]  ← Focus heavily on word 2
```
Softmax converts scores to a probability distribution: all values `>0`, sum to `1`.

**Step 4: Blend the Information**
```
output = weights @ V
```
Multiply each value vector by its weight, then sum. Result: **a weighted blend of all words**.

### Visual: How Attention Actually Works

With sentence: **"The cat sat on the mat"**

When processing word **"sat"**:

```
sat's query looks at all keys:
├─ "the":  0.05 match (not relevant)
├─ "cat":  0.80 match (relevant noun!)
├─ "sat":  0.90 match (myself, useful)
├─ "on":   0.30 match (preposition)
├─ "the":  0.05 match
└─ "mat":  0.75 match (relevant noun!)

Attention weights: [0.05, 0.25, 0.30, 0.10, 0.05, 0.25]
                    ↑cat  ↑sat ↑mat (where focus goes)

Output = 0.25*cat_value + 0.30*sat_value + 0.25*mat_value + ...
       = blended representation from relevant words
```

Instead of sequential memory,
we compute **relevance** and **blend** information.

Every token can attend to every other token.

No relay race.
No memory compression.
No long dependency chain.

---

## Visual: How Attention Connects Words

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Ajf__2D8RNCzefwS0TP1Kyg.gif)

![Image](https://raw.githubusercontent.com/jessevig/bertviz/master/images/head-view.gif)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A3_8nkZA9Rn0fyda7cN3-Ag.png)

![Image](https://www.researchgate.net/publication/370594205/figure/fig4/AS%3A11431281156404443%401683515429349/T-Image-View-a-Original-image-b-Transparency-attention-heatmap-We-highlight-the.ppm)

In attention:

* “delayed” can directly connect to “flight”
* It can ignore “storm”
* It dynamically decides importance

This is not memory.

This is **relevance computation**.

---

## Why Attention Won — Detailed Comparison

### Performance Comparison Table

| Aspect | RNN | LSTM | Attention |
|--------|-----|------|-----------|
| **Processing** | Sequential (word by word) | Sequential (word by word) | Parallel (all at once) |
| **Path to connect words** | 99 steps for 100 tokens | 99 steps for 100 tokens | Direct (1 step) |
| **Gradient flow** | Multiplies repeatedly ✗ | Better but still repeated ✓ | Direct, no multiplication ✅ |
| **Long-range deps** | ❌ Vanish (>20 tokens) | ⚠️ Slow (>100 tokens) | ✅ Direct (any distance) |
| **Memory bottleneck** | Single fixed vector | Single fixed vector | None (full context) |
| **GPU efficient** | ❌ Poor (sequential) | ❌ Poor (sequential) | ✅ Excellent (parallel) |
| **Training speed** | Slow (1x baseline) | Slow (1x baseline) | 100x+ faster |
| **Buillt GPT/Claude?** | ❌ No | ❌ No | ✅ Yes |

### Why Implementation Matters

**RNN/LSTM Architecture:**
```
Word 1 → Hidden State 1 → Word 2 → Hidden State 2 → ... → Word 100
         (must fit all memory here)
```
Problem: Hidden state is a bottleneck. All context compressed into one vector.

**Attention Architecture:**
```
Word 1 ─┐
Word 2 ─┼─→ Attention Pool ← Query: What's relevant?
Word 3 ─┤   Multiple connections, no compression
...     │   Direct relationship computation
Word 100┘
```
Solution: No compression. Every word keeps its full context.

### 1️⃣ **No Sequential Dependency**

All tokens are processed in parallel.

```
Traditional:  Layer 1 (word1) → Layer 1 (word2) → Layer 1 (word3)
              [Sequential, slow on GPU]

Attention:    Layer 1 (word1)
              Layer 1 (word2)  ← All at the same time!
              Layer 1 (word3)
              [Parallel, GPU-native]
```

GPUs have thousands of cores. Sequential processing wastes them. Attention uses them fully.

### 2️⃣ **No Information Bottleneck**

Each token sees the entire sentence.

```
RNN:  word1 → (compress) → hidden1 → ... → (compress) → hiddenN
              └─ Information squeezed into single vector ─┘

Attention: word1 ←→ word2 ←→ word3 ←→ ... ←→ wordN
           All words connected directly, no compression
```

### 3️⃣ **Language Is Relational, Not Linear**

Grammar is hierarchical.
Meaning is contextual.
Dependencies are long-range and sometimes backward.

Attention models relationships directly.

---

## The Deep Insight Most Blogs Skip

RNN assumed:

> Sequence = Memory Pipeline

Attention assumes:

> Sequence = Fully Connected Graph

That shift is the real revolution.

Not just better gradients.
Not just better memory.

A new worldview.

---

## Why This Changed AI Forever

Once attention removed recurrence:

* Models scaled
* Parallelization unlocked
* Pretraining exploded
* Transformers emerged
* LLMs became possible

GPT didn’t beat RNNs by being bigger.

It beat them by changing the architecture.

---

## Final Thought

RNN tried to remember everything.
LSTM tried to remember selectively.
Attention stopped remembering sequentially
and started relating globally.

That’s why it won.

And that’s why every modern LLM is built on it.


-   By Md Parwez (written by me and enhanced by gpt) \| Next-Token Lab

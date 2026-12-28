# Module 1 - LLM Fundamentals

> **How to read this document**
>
> - **My Answer**: my original response to the checkpoint question (kept verbatim).
> - **Improvements**: corrections or clarifications to my answer.
> - **Staff Level Improvements**: what a staff-level engineer should additionally be able to explain.
> - **Module 2, Module 3, ...**: later modules of my 48-hour learning plan (Module 2 covers LLM inference). They are mentioned where a concept in these notes connects forward.

## Contents

- [The Big Picture](#the-big-picture)
- [Lesson 1.1 - What exactly is an LLM?](#lesson-11---what-exactly-is-an-llm)
- [Lesson 1.2 - Tokenization and BPE](#lesson-12---tokenization-and-bpe)
- [Lesson 1.3 - Embeddings and Positional Encoding](#lesson-13---embeddings-and-positional-encoding)
- [Lesson 1.4 - Transformer Architecture](#lesson-14---transformer-architecture)
- [Lesson 1.5 - Inside the Transformer Block](#lesson-15---inside-the-transformer-block)

## The Big Picture

Lessons 1.1 to 1.5 each cover one stage of this pipeline. The table below the diagram shows the shape of the data leaving each stage.

```mermaid
flowchart LR
    A["Text prompt"] --> B["Tokenizer<br/>(Lesson 1.2)"]
    B --> C["Token IDs"]
    C --> D["Embedding lookup<br/>+ position information<br/>(Lesson 1.3)"]
    D --> E["Transformer layers × N<br/>(Lessons 1.4 and 1.5)<br/>each layer: Norm → Attention → Add,<br/>then Norm → FFN → Add"]
    E --> F["Final norm +<br/>output layer<br/>(Lessons 1.3 and 1.5)"]
    F --> G["Logits over the vocabulary"]
    G --> H["Decoding<br/>(greedy / sampling)<br/>(Lesson 1.1)"]
    H --> I["Next token"]
    I -. "append to sequence" .-> C
```

| Stage | Lesson | Shape of what leaves the stage |
| :--- | :--- | :--- |
| Tokenizer | 1.2 | `[seq_len]` token IDs |
| Embedding lookup + position | 1.3 | `[seq_len, d_model]` |
| Transformer layers × N | 1.4, 1.5 | `[seq_len, d_model]` (every layer keeps the same shape) |
| Final norm + output layer | 1.3, 1.5 | `[seq_len, vocab_size]` logits (at inference only the last row is needed) |
| Decoding | 1.1 | one token |

---

## Lesson 1.1 - What exactly is an LLM?

An LLM is fundamentally a **next-token-prediction machine**. It does not generate an entire paragraph in a single operation; instead, it predicts the next token, appends it to the existing sequence, and repeats this process iteratively.

At each step the model produces a probability distribution over the vocabulary, and a **decoding strategy** (greedy, temperature, top-k, top-p) selects the next token from it.

```mermaid
flowchart TD
    A["Prompt tokens"] --> B["Forward pass through the model"]
    B --> C["Probability distribution over the next token"]
    C --> D["Decoding strategy<br/>(greedy, temperature, top-k, top-p)"]
    D --> E["Selected token"]
    E --> F["Append token to the sequence"]
    F --> G{"Stop token or<br/>max length reached?"}
    G -- "No" --> B
    G -- "Yes" --> H["Final response"]
```

### Training vs. Inference

These are two fundamentally different operations:

1. **Training**: The model learns patterns from enormous amounts of text. During training, if the model predicts the wrong token, its parameters are adjusted to reduce the prediction error. This happens billions or trillions of times across the training data.
2. **Inference**: The model uses the parameters learned during training to generate responses to new prompts. The model's weights generally remain unchanged during ordinary inference.

| Characteristic | Training | Inference |
| :--- | :--- | :--- |
| **Objective** | Learn parameters | Generate predictions |
| **Data** | Training dataset | User prompt/context |
| **Weights** | Updated | Usually fixed |
| **Computation** | Forward + backward pass | Forward pass |
| **Memory** | Weights, gradients, activations, optimizer states | Weights, KV cache, activations |
| **Cost** | Large training compute | Repeated serving compute |

### Model vs. Harness

An LLM on its own only reads tokens and produces tokens. Everything else comes from the **harness**, the software wrapped around the model.

| Component | Responsibility |
| :--- | :--- |
| **Model** | Knowledge and reasoning. Decides what to do next, including requesting a tool call. |
| **Harness** | Tool execution, controlled access to the environment, permissions, timeouts, context and state management, validation of tool output. |

```mermaid
sequenceDiagram
    participant U as User
    participant H as Harness
    participant M as Model
    participant E as Environment

    U->>H: My program segfaults
    H->>M: Prompt + available tool definitions
    M-->>H: Tool call request (run gdb)
    H->>E: Execute command with timeout and permissions
    E-->>H: stdout, stderr, exit code
    H->>M: Tool result
    M-->>H: Diagnosis or next step
    H-->>U: Response
```

---

### Knowledge Checkpoint

#### 1. Next-token prediction: How does an LLM generate an entire paragraph, given that it predicts one token at a time?

- **My Answer:** It looks at the entire input text provided by the user and generates the next best token. That token is appended to the input sequence, and this happens in a loop until the paragraph is generated.
- **Improvements:** The model doesn't necessarily look at the *entire* input text; it processes the available context within its **context window**, subject to its attention architecture and masking rules. Also, it doesn't always select the absolute highest-probability token. Depending on the **decoding strategy**, it can sample from a probability distribution.
- **Staff Level Improvements:** Explain that **autoregressive generation** is iterative: each generated token becomes part of the context for all subsequent predictions.

#### 2. Training vs. Inference: What's the fundamental difference? Why don't we normally update model weights during inference?

- **My Answer:** Training is when the model uses enormous training data to compute model parameters. Inference is when it uses those learned parameters to make predictions on user queries. Weights are usually fixed during inference because we are predicting the next token based on previously gained knowledge.
- **Improvements:** During training, the model performs a **forward pass** to calculate predictions and a **backward pass** to calculate gradients. An optimizer uses those gradients to update model weights. During inference, we generally only perform the forward pass. Training requires significantly more computation and memory due to gradient calculations and **optimizer states**. Other reasons weights stay fixed at inference: the same weights serve many users concurrently (updating them per request would mix users' data and make behavior non-reproducible), online updates risk instability and forgetting, and the model can already adapt within a request through the prompt (**in-context learning**).
- **Staff Level Improvements:** Be able to explain the technical difference between **model weights**, **gradients**, **activations**, and **optimizer states**.

#### 3. Model vs. Harness limitation: If an LLM knows how to debug C++ but cannot execute GDB or shell commands, where is the limitation?

- **My Answer:** The limitation is in the tool usage, specifically the ability to collect information from the environment to help the user unblock themselves.
- **Staff Level Improvements:** The **model** provides reasoning and knowledge. The **harness** provides capabilities and controlled access to the environment. For example, a model may know how to diagnose a segmentation fault, but without access to the process, core dump, or debugger, it cannot independently investigate the actual failure.

#### 4. Improving the model vs. harness: Give one example of improving the model and one example of improving the harness for a Linux debugging agent.

- **My Answer:**
  - *Improving the model:* Teach the model more about Linux, debugging concepts, and how to interpret stack traces.
  - *Improving the harness:* Build tools that can access the environment to run programs, collect logs, and parse those logs to extract relevant details like stack traces.
- **Staff Level Improvements:** The harness should not blindly trust tool output. It should validate exit codes, capture `stderr`, handle timeouts, and preserve execution state. For example, a test command that times out should be handled differently from one that exits with a compilation error. This is where agent engineering starts becoming **distributed systems engineering**.

---

## Lesson 1.2 - Tokenization and BPE

### What is a token?

A token is a unit of text that the model processes. A token can be:

1. An entire word.
2. Part of a word.
3. A punctuation mark.
4. A whitespace-containing text fragment.
5. A special token.

The model doesn't directly process English words; it processes numerical token IDs.

### Why don't we use one token per word?

Imagine we create a vocabulary containing every possible English word. There are several problems:

1. New words constantly appear.
2. Programming languages contain identifiers that may never have appeared in training.
3. Different languages have different vocabularies.
4. A huge vocabulary increases the size of the model's output layer (and its embedding matrix).

Instead, modern tokenizers often use **subword tokenization**. This allows the tokenizer to break unfamiliar words into smaller pieces. For example: `unbelievable` → `un` + `believ` + `able`. The exact splitting depends on the tokenizer.

### Byte Pair Encoding (BPE)

BPE is one popular algorithm for building a subword vocabulary. The basic intuition is simple: frequently occurring sequences of characters are progressively merged into larger tokens. Initially, we represent text as individual characters (or, in byte-level BPE as used by GPT-style tokenizers, individual bytes). Then BPE repeatedly:

1. Counts adjacent symbol pairs.
2. Finds the most frequent pair.
3. Merges that pair into a new symbol.
4. Repeats until the vocabulary reaches the desired size.

```mermaid
flowchart TD
    A["Start: split text into characters or bytes"] --> B["Count adjacent symbol pairs"]
    B --> C["Merge the most frequent pair into a new symbol"]
    C --> D{"Desired vocabulary<br/>size reached?"}
    D -- "No" --> B
    D -- "Yes" --> E["Final vocabulary + ordered merge rules"]
```

For example:

```text
l + o  -> lo
lo + w -> low

Eventually, "low" becomes a single token.
```

At inference time, the tokenizer applies the learned merge rules, in order, to new text.

---

### Knowledge Checkpoint

#### 1. Why do modern LLMs use subword tokenization instead of having one token for every possible word?

- **My Answer:** Using a token per word has several downsides: new words can come in at any time, the model output layer can become large, and if the model is specific to helping build computer programs, the programming languages can contain constructs that might not appear in training data.
- **Improvements:** Along with the three identified problems, we can also state this: subword tokenization allows the model to represent previously unseen words using combinations of known tokens.

#### 2. Suppose you encounter a completely new programming identifier: `calculateCustomerSubscriptionRenewal`. How could a subword tokenizer represent this identifier even if it has never seen the complete identifier before?

- **My Answer:** It breaks the gigantic word into subword tokens that it knows about and has already identified. These are tokens that it learned during the training phase.
- **Improvements:** The tokenizer doesn't need to have seen the complete identifier before. It uses its existing vocabulary and learned tokenization rules to break it down. A plausible (illustrative) split is `calculate` + `Customer` + `Subscription` + `Renewal`. With byte-level BPE, any text can be represented, because the tokenizer can always fall back to individual bytes.

#### 3. If two documents contain exactly 1,000 words each, will they necessarily consume the same number of tokens? Why?

- **My Answer:** No, the tokenizer does not consume a token per word. The actual token consumption depends on the document content, the language used, and the tokenizer strategy during training.
- **Improvements:** Correct. Code, rare words, numbers, and non-English text typically split into more tokens per word than common English prose. For English prose, a rough rule of thumb is about 0.75 words per token (1,000 words is roughly 1,300 tokens), but only a specific tokenizer can give the exact count.

---

## Lesson 1.3 - Embeddings and Positional Encoding

### Why do we need embeddings?

A tokenizer converts text into token IDs, but a neural network cannot inherently understand the semantic meaning of these numbers. To solve this, we convert token IDs into **embeddings**: dense numerical vectors representing tokens in a **learned vector space**. These vectors are learned during training, so tokens that are used in similar ways end up with similar vectors.

An input embedding is a lookup, so a token gets the same vector wherever it appears. The context-dependent meaning is built later, by the Transformer layers (see Lesson 1.4).

For example, for `"I love programming"`:

| Token | Token ID (illustrative) | Embedding vector (illustrative) |
| :--- | :--- | :--- |
| `I` | 40 | `[0.2, 0.5, 0.1, 0.8]` |
| `love` | 982 | `[0.7, 0.3, 0.9, 0.2]` |
| `programming` | 5821 | `[0.4, 0.8, 0.2, 0.6]` |

### How are embeddings generated?

An LLM maintains an **embedding matrix**. For example:

1. Vocabulary size: 50,000 tokens
2. Embedding dimension: 4,096

The resulting matrix contains `50,000 x 4,096` parameters. When the tokenizer produces a token ID, the model performs a table lookup to retrieve the corresponding row in the matrix. This is a direct retrieval, not a separate neural network prediction.

For example:

```text
Token ID = 982

Embedding lookup:
E[982] = [0.12, 0.45, 0.32, ...]
```

### How do we encode position?

Consider these two sentences:

1. "The dog chased the cat."
2. "The cat chased the dog."

The words are the same, but their positions, and therefore their meanings, differ. Self-attention by itself has no notion of order, and token embeddings alone do not convey it, so Transformers require positional information.

The conceptual representation for additive schemes is: `Input Embedding = Token Embedding + Position Embedding`.

Common approaches include:

| Approach | How position is injected |
| :--- | :--- |
| **Sinusoidal positional encoding** | Fixed sine/cosine vectors added to the token embeddings. |
| **Learned positional embeddings** | A trainable vector per position index, added to the token embeddings. |
| **Rotary Position Embeddings (RoPE)** | Queries and keys are rotated by a position-dependent angle inside attention. Nothing is added to the input embedding. |

---

### Knowledge Checkpoint

#### 1. Why can't we directly feed token IDs such as [40, 982, 5821] into a Transformer and expect it to understand the meaning of the words?

- **My Answer:** Those token IDs don't mean anything to the model. The model has a learned vector space that it got through training by looking at the input text. Translating the token IDs into embeddings allows the model to recognize what it learnt during training and use this to generate the next token in the sequence.
- **Improvements:** Token ID identifies a row in the embedding matrix. The model retrieves the corresponding vector. That vector becomes an input to the Transformer layers. The Transformer processes it in context with other token representations. Embeddings are learned representations, not complete definitions of words.

#### 2. Suppose our vocabulary has 50,000 tokens and our embedding dimension is 4,096. How many parameters are in the embedding matrix?

- **My Answer:** 50000 * 4096 parameters
- **Improvements:** 50,000 × 4,096 = 204,800,000, or about 205 million parameters.
- **Staff Level Improvements:** The output (unembedding) layer is another `vocab × embedding_dim` matrix unless its weights are tied to the input embeddings. This is why vocabulary size affects model size twice.

#### 3. Why do Transformers need positional information? What would go wrong if the model knew which words existed in a sentence but didn't know their positions?

- **My Answer:** In most languages the position of a word in a sentence can alter the overall meaning. So it is important for the model to know not only what the word means aka token embedding but also its overall position aka positional embedding so the model gets the full context
- **Improvements:** Without positional information, a Transformer would have no explicit representation of the order in which tokens appeared. Positional information is not necessarily added as a separate vector in every modern architecture. Some architectures, such as those using RoPE, incorporate positional information through transformations of attention queries and keys.

---

## Lesson 1.4 - Transformer Architecture

### What is a Transformer?

A Transformer is a neural network architecture designed to understand relationships between elements in a sequence (such as words in a sentence, tokens in source code, or events in a log) and use those relationships to produce useful representations or predictions. It is the architecture behind most modern large language models (LLMs), including GPT, Llama, and many others.

### Why do we need a Transformer?

Imagine you give a model this sentence: `The engineer fixed the server because it was broken.` To understand the sentence, the model needs to determine what `it` refers to. It needs to understand that:

1. "Engineer" is the person performing the action.
2. "Fixed" describes the action.
3. "Server" is the object being fixed.
4. "It" refers to the server.

In other words, understanding a word requires understanding its relationship with other words in the sequence. This is the central problem Transformers address: how can a model determine which other parts of an input are relevant to understanding each element?

### How did models approach this before Transformers?

Before Transformers became dominant, two popular approaches were Recurrent Neural Networks (RNNs) and Long Short-Term Memory networks (LSTMs). They processed sequences one element at a time. For example: `The (1) → engineer (2) → fixed (3) → the (4) → server (5)`. Key limitations of this approach are:

1. Difficult to parallelize sequence processing during training.
2. Information from earlier tokens can become harder to retain over long sequences.
3. Long-range relationships can be difficult to learn.

Transformers introduced a different approach. Instead of processing tokens strictly one at a time, a Transformer can process all input tokens in parallel during training and use self-attention to learn relationships between them. This is the key innovation.

> **Note:** This parallelism applies to training and to processing the prompt (the "prefill" step). Generating the *output* is still autoregressive, one token at a time, as described in Lesson 1.1.

### What exactly happens inside a Transformer?

At a high level, a Transformer consists of several layers stacked on top of one another. A typical Transformer layer contains two major computational components:

1. **Self-attention:** Determines how much each token should use information from other tokens.
2. **Feed-forward network (FFN):** Further processes the information for each token.

It also uses residual connections and normalization to make deep networks train effectively.

```mermaid
flowchart TD
    X["Token representations in"] --> N1["Normalize"]
    N1 --> A["Self-attention<br/>mixes information across tokens"]
    A --> P1(("+"))
    X -. "residual connection" .-> P1
    P1 --> N2["Normalize"]
    N2 --> F["Feed-forward network<br/>processes each token independently"]
    F --> P2(("+"))
    P1 -. "residual connection" .-> P2
    P2 --> Y["Token representations out<br/>(input to the next layer)"]
```

> **Note:** This diagram shows the **pre-norm** layout used by most modern LLMs: normalize, run the sub-layer, then add the result back to the untouched input (the "+" circle). The original Transformer used **post-norm**, which adds first and then normalizes. Lesson 1.5 explains each piece in detail.

### Why is it called a Transformer?

Intuitively, the name reflects the model's ability to transform input representations into increasingly useful, context-aware representations. For example, consider the word "Java":

1. In "I write Java applications," it refers to a programming language.
2. In "I visited Java last year," it refers to an island.

The initial token representation is not enough to distinguish these meanings. As it passes through Transformer layers, attention incorporates surrounding context and creates a representation that reflects the intended meaning.

### Three Major Transformer Architectures

| | Encoder-only | Decoder-only | Encoder-Decoder |
| :--- | :--- | :--- | :--- |
| **Examples** | BERT | GPT, Llama | T5 |
| **Attention** | Bidirectional | Causal (masked) | Bidirectional in the encoder; causal in the decoder, plus cross-attention to the encoder output |
| **Typical training objective** | Masked language modeling | Next-token prediction | Sequence-to-sequence (T5 uses span corruption) |
| **Typical uses** | Classification, embeddings, search | Text and code generation, chat, agents | Translation, summarization |

```mermaid
flowchart LR
    subgraph ENC["Encoder-only (BERT)"]
        direction TB
        E1["Input tokens"] --> E2["Bidirectional self-attention layers"]
        E2 --> E3["Contextual representations<br/>(classification, embeddings)"]
    end
    subgraph DEC["Decoder-only (GPT, Llama)"]
        direction TB
        D1["Prompt tokens"] --> D2["Causal self-attention layers"]
        D2 --> D3["Next-token prediction<br/>(generation)"]
    end
    subgraph ED["Encoder-Decoder (T5)"]
        direction TB
        S1["Source tokens"] --> S2["Encoder<br/>(bidirectional)"]
        S2 -- "cross-attention" --> S3["Decoder<br/>(causal)"]
        S3 --> S4["Output tokens"]
    end
```

The difference between bidirectional and causal attention is which tokens each token is allowed to attend to. Take the sequence `The cat sat down`:

| Token (row) attends to (column) | The | cat | sat | down |
| :--- | :---: | :---: | :---: | :---: |
| **The** | ✓ | ✗ | ✗ | ✗ |
| **cat** | ✓ | ✓ | ✗ | ✗ |
| **sat** | ✓ | ✓ | ✓ | ✗ |
| **down** | ✓ | ✓ | ✓ | ✓ |

This is the **causal** pattern used by decoder-only models. In a **bidirectional** (encoder) model, every cell would be ✓.

---

### Knowledge Checkpoint

#### 1. What problem does a Transformer solve that makes it different from an RNN or LSTM?

- **My Answer:** RNNs or LSTMs process tokens one at a time in a sequence. This makes it difficult to parallelize the task, it also make it difficult to learn relationships between words in a large input text or to retain learned information over long sequences
- **Improvements:** RNNs can learn relationships across long sequences, but information can become difficult to preserve as the sequence grows. LSTMs were specifically designed to mitigate this problem. Self-attention also gives every token a direct path to every other token, so distance no longer forces information through many sequential steps.

#### 2. Why would a Transformer need self-attention to understand the sentence "The engineer fixed the server because it was broken"?

- **My Answer:** It needs to understand the different words and their actions in the sentence before understanding what the words it ultimately refers to. To a human that might occur naturally but to a machine / algorithm that is not the case
- **Improvements:** Attention doesn't explicitly perform grammatical reasoning or resolve pronouns using hard-coded rules. It learns statistical relationships that help produce context-aware representations. Concretely, self-attention rebuilds each token's representation as a weighted mix of the other tokens' representations. After training, `it` tends to put high weight on `server`, so its updated representation carries information about what it refers to.

#### 3. What is the main difference between a decoder-only Transformer such as GPT and an encoder-only Transformer such as BERT?

- **My Answer:** Different attention mechanism and the architectures solve different use cases.
- **Improvements:** The attention pattern is the key distinction. **Encoder-only (BERT)** uses bidirectional attention: a token can attend to tokens both before and after it. **Decoder-only (GPT)** uses causal attention: a token can attend only to previous tokens and itself, which enables next-token generation.

---

## Lesson 1.5 - Inside the Transformer Block

Lesson 1.4 introduced the block at a high level. This lesson opens it up: the block itself, residual connections, layer normalization, multi-head self-attention, and the feed-forward network.

> **Terminology:** a **layer** and a **block** mean the same thing here: one attention sub-layer plus one FFN sub-layer, each with its own residual connection and normalization. A **sub-layer** is one of those two parts.

### The block at a glance: shapes and equations

The data flowing through the model is a matrix with **one row per token** and **one column per feature**.

- **`seq_len`**: the number of tokens currently in the sequence. It grows by one each time a token is generated, up to the context window.
- **`d_model`**: the length of each token's vector (the embedding dimension). It is fixed by the model design.

For `"I love programming"` with an illustrative `d_model = 4`, the input is a `[3, 4]` matrix:

| Token (row) | f1 | f2 | f3 | f4 |
| :--- | :---: | :---: | :---: | :---: |
| `I` | 0.2 | 0.5 | 0.1 | 0.8 |
| `love` | 0.7 | 0.3 | 0.9 | 0.2 |
| `programming` | 0.4 | 0.8 | 0.2 | 0.6 |

A block returns a matrix of the **same shape**. That is why blocks can be stacked, and why the residual addition `x + something` is valid.

The block, read as code (modern **pre-norm** form):

```python
def block(x):                        # x: [seq_len, d_model]
    x = x + attention(norm(x))       # sub-layer 1: tokens exchange information
    x = x + ffn(norm(x))             # sub-layer 2: each token processed on its own
    return x                         # same shape as the input
```

`x = x + ...` is an assignment, not algebra. Read it inside-out: copy `x`, normalize the copy, run the sub-layer on it, and add the result back to the original `x`. The sub-layer output is only an **update**, not the new representation.

```mermaid
flowchart TD
    X["x = block input<br/>[seq_len, d_model]"] --> N1["Norm"]
    N1 --> A["F₁(x) = Attention(Norm(x))<br/>multi-head self-attention:<br/>tokens exchange information"]
    A --> P1(("+"))
    X -. "x (residual path)" .-> P1
    P1 -- "y₁ = x + F₁(x)" --> N2["Norm"]
    N2 --> F["F₂(y₁) = FFN(Norm(y₁))<br/>each token processed independently"]
    F --> P2(("+"))
    P1 -. "y₁ (residual path)" .-> P2
    P2 --> Y["y₂ = y₁ + F₂(y₁) = block output<br/>[seq_len, d_model]"]
```

> **Reading the labels:** every sub-layer follows the same pattern `y = x + F(x)`. `x` is what flows in, `F` is the sub-layer together with the norm in front of it (it computes the *edit*), and `y` is what flows out. The first sub-layer's output `y₁` is the second sub-layer's input, and the block output `y₂` becomes the `x` of the next layer. In the Python code above, the single variable `x` is reassigned at each step; the diagram gives each intermediate value its own name so you can follow it.

| Model | Layers (N) | d_model |
| :--- | ---: | ---: |
| Original Transformer (base) | 6 encoder + 6 decoder | 512 |
| Llama 3 8B | 32 | 4,096 |
| GPT-3 175B | 96 | 12,288 |

**Shapes during generation.** The prompt is processed once as the full `[seq_len, d_model]` matrix (prefill). Because of causal masking, existing rows do not change when a token is appended, so decode pushes only the new token's row, `[1, d_model]`, through the blocks. Its attention reads the previously computed Keys and Values from the **KV cache** (Module 2). Only the last row of the final output goes through a final norm and the output (unembedding) layer to produce next-token logits.

### Residual Connections

A residual connection computes `y = x + F(x)` instead of `y = F(x)`. Think of it as "keep the draft, apply suggested edits": `F(x)` computes the edit (the layer's weights do the work), and the `x + ...` applies it (a plain addition with no weights).

This happens at **every sub-layer**, twice per layer (around attention and around the FFN). A 96-layer model has 192 residual additions. Each `y` becomes the next sub-layer's `x`, so the draft evolves. Unrolled:

```text
x0 = [0.7, 0.3, 0.9, 0.2]                          (embedding of "love", illustrative)
x1 = x0 + e1 = [0.8, 0.1, 0.9, 0.5]                (e1 = layer 1 attention edit)
x2 = x1 + e2 = [0.7, 0.3, 1.0, 0.5]                (e2 = layer 1 FFN edit)
...
x_final = x0 + e1 + e2 + ... + e_n
```

Why they are needed:

1. **Gradient flow.** `∂y/∂x = I + ∂F/∂x`. The identity term gives gradients a direct path to early layers. Without it, a gradient shrunk by 0.9× per layer over 96 layers becomes 0.9⁹⁶ ≈ 4×10⁻⁵, so the early layers barely learn.
2. **Easier learning.** A layer only has to learn a *correction*. If `F ≈ 0`, the layer is a harmless no-op.
3. **Information preservation.** Without a residual, `F` would have to rebuild everything useful about `x` itself.

Caveats: "kept" does not mean "untouchable" (a later edit can partly cancel earlier content), and edits are not independent (`e2` is computed from `x1`, not `x0`).

### Layer Normalization

LayerNorm normalizes **one token's vector across its `d_model` features**:

```text
LN(x) = γ ⊙ (x − μ) / √(σ² + ε) + β        (γ, β are learned, size d_model)
```

Worked example, `x = [2, 4, 6, 8]`: mean 5, variance 5, so the output is `[-1.342, -0.447, 0.447, 1.342]`. The vector `[200, 400, 600, 800]` gives the same output: LayerNorm removes the **scale** and keeps the **pattern**.

Why it is needed: each layer adds to the residual stream, so its scale tends to grow with depth. Very large values can saturate softmax and destabilize training. Normalizing the input to each sub-layer keeps it in a well-behaved range.

- It never mixes tokens (only attention does) and uses no batch statistics, so it works with batch size 1 and variable sequence lengths.
- **RMSNorm** (used by Llama) skips mean-centering and the bias: `x / RMS(x) · γ`. For the same example: `[0.365, 0.730, 1.095, 1.461]`. It is cheaper and works about as well.

> **Note:** In pre-norm, the norm sits on the *branch* (a normalized copy goes into the sub-layer), while the residual stream itself stays un-normalized. Think of the stream as a highway that keeps accumulating, with a volume leveler before each exit.

### Multi-Head Self-Attention (MHSA)

Each token's vector is projected into three vectors:

- **Query**: what this token is looking for.
- **Key**: what this token offers for matching.
- **Value**: the information it passes along if matched.

```text
Attention(Q, K, V) = softmax( Q·Kᵀ / √d_head + causal_mask ) · V
```

Each token's output is a **weighted average of Value vectors**, with weights from how well its Query matches the other tokens' Keys. (Lesson 1.6 works through this with numbers.)

```mermaid
flowchart LR
    X["Normed x<br/>[T, d_model]"] --> Q["x · W_Q gives Q"]
    X --> K["x · W_K gives K"]
    X --> V["x · W_V gives V"]
    Q --> S["Split into h heads<br/>d_head = d_model / h"]
    K --> S
    V --> S
    S --> H["Each head runs attention<br/>in parallel"]
    H --> C["Concatenate heads<br/>[T, d_model]"]
    C --> O["· W_O gives output<br/>[T, d_model]"]
```

**Why multiple heads.** Each head has its own W_Q, W_K, W_V and attends independently, so different heads can specialize (local syntax, coreference such as `it → server`, delimiter matching in code). The total cost stays about the same as one wide head. Specialization is an empirical observation, not a guarantee, and some heads are redundant.

**Why the weight matrices are `d²`.** Each of W_Q, W_K, W_V, W_O maps a `d_model`-long vector to another `d_model`-long vector, so it has `d_model × d_model` weights. Concatenating `h` heads of size `d_head` gives `h × d_head = d_model` outputs.

| Matrix | Shape | Parameters (d = 4,096) |
| :--- | :--- | ---: |
| W_Q | `[d, d]` | 16.8M |
| W_K | `[d, d]` | 16.8M |
| W_V | `[d, d]` | 16.8M |
| W_O | `[d, d]` | 16.8M |
| **Total (full MHA)** | | **≈ 67.1M** |

- Per head, `W_Q^(i)` is `[4096, 128]` = 524,288 parameters. Across 32 heads that is 16,777,216, the same as one `[d, d]` matrix. **The number of heads does not change the parameter count.**
- Each head reads the **full** `d_model` input; heads differ in their outputs, not their inputs.
- Parameters do not depend on `seq_len`; the same weights apply to every token.
- **GQA** (Llama 3 8B: 32 query heads, 8 K/V heads) makes W_K and W_V `[4096, 1024]` = 4.2M each, so attention is ≈ 41.9M per layer.

### Feed-Forward Network (FFN)

```text
FFN(x) = W₂ · activation(W₁ · x)        # d_model → d_ff (about 4x) → d_model
```

It is **position-wise**: the same weights apply to every token independently, with no mixing across tokens.

**Why a non-linearity is needed:**

1. **Stacked linear layers collapse.** `W2 · (W1 · x) = (W2 · W1) · x`, which is one matrix. Without a non-linearity, 96 layers would be no more powerful than one.
2. **A linear function cannot express "if" or "and".** It only computes weighted sums, so it cannot say "A matters only if B is present" (XOR is the classic example). Language and code are full of such interactions.

A ReLU (`max(0, z)`) acts as a **gate**. `W₁` creates many "detectors" (4d of them), the activation lets each fire only if its pattern is strong enough, and `W₂` writes an edit back into the residual stream for each detector that fired.

> **Note:** Attention is not purely linear. The softmax makes the mixing weights depend on the input, but it only decides *how much* to take from each token. The vectors being mixed are still linear projections of the inputs. Attention is good at **routing** information between tokens and weak at **computing new features** within a token; that is the FFN's job.

**Parameters.** A classic FFN has 2 × d × 4d = 8d² ≈ 134M parameters, versus 4d² for attention, so about **two-thirds of each layer's parameters sit in the FFN**. Modern models use gated variants such as **SwiGLU**.

**Sanity check with Llama 3 8B** (SwiGLU, `d_ff = 14,336`):

```text
Attention per layer (GQA):       41.9M
FFN per layer (3 matrices):     176.2M
One layer:                      218.1M
× 32 layers:                    6.98B
+ input and output embeddings
  (2 × 128,256 × 4,096):         1.05B
Total:                          ≈ 8.03B   (matches the published size)
```

---

### Knowledge Checkpoint

#### 1. What is a Transformer block, and what are its two sub-layers? Why must its input and output shapes match?

- **My Answer:** A transformer block is one repeatable unit of at least Attention and Feed Forward Neural Network components. Most modern Transformer architectures like Llama or GPT stack multiple such transformer block. Its input and output shapes must match because the output of one layer acts as the input to the next layer in the stack. Stacking only works if the input and output dimensions are maintained the same.
- **Improvements:** Correct. Two additions. First, each sub-layer is wrapped with a normalization and a residual connection, so the block is really `norm → sub-layer → add`, twice. Second, matching shapes is also required by the residual addition `x + F(x)`, not only by stacking. The shape is `[seq_len, d_model]`: the same number of tokens and the same vector length per token.
- **Staff Level Improvements:** Attention is the only sub-layer where tokens exchange information; the FFN works on each row independently. Uniform blocks with a fixed-shape activation are also what make **pipeline parallelism** (Module 2) practical: layers are split across GPUs and the `[seq_len, d_model]` activation is passed between stages.

#### 2. What are residual connections, and why does a deep stack of layers need them?

- **My Answer:** Residual Connections helps a transformer preserve prior content before applying the current layer or sub-layers's edits. Without residuals, if we just do y = F(x) we forget the information that x contained and have to re-learn this. Residual connections also play an important part when it comes to training in a deep stack of transformer blocks. The learning needs to back propagate from the topmost layer to the bottommost layer. If there are no residual connections from the top layer to the intermediate layers then the learning essentially becomes non existent which slows down training and the bottom layers do not learn anything
- **Improvements:** Good. Two refinements. First, the shortcut is not from the top layer to the intermediate layers: there is an identity path around **each sub-layer** in every block, and chained together they form a continuous path from the output back to the input. Mathematically, `∂y/∂x = I + ∂F/∂x`, so the gradient always has a term that the layer does not shrink. Second, without residuals the gradient typically *shrinks* toward zero (vanishing gradients) rather than being literally non-existent, for example 0.9⁹⁶ ≈ 4×10⁻⁵. Another benefit: if `F(x) ≈ 0`, a layer is a harmless no-op, so extra depth rarely hurts.
- **Staff Level Improvements:** Unrolled, `x_final = x0 + e1 + e2 + ... + e_n`. This is the **residual stream** view: each sub-layer reads the current stream and writes an additive edit. Edits can partly cancel earlier ones, so "preserved" means "carried forward by default". There are two residual additions per layer (192 in a 96-layer model). Pre-norm keeps this identity path free of normalization, which is one reason it trains more stably in very deep models.

#### 3. What is Layer Normalization?

- **My Answer:** Layer Norm scales and normalizes the values. It is useful to prevent numbers from going too large. Large numbers can hamper with training. Normalizing values keeps the pattern while removing the scale. Layer Norm is preferred over Batch Norm as it works with batch size of 1 and does not need to maintain running averages
- **Improvements:** Correct. One precision: LayerNorm normalizes **each token's vector across its `d_model` features** (not across tokens or across the batch), then applies a learned scale `γ` and shift `β`. That is why it needs no batch statistics and handles variable-length sequences. Large values hurt because they can saturate softmax and destabilize gradients, and the residual stream tends to grow with depth because every layer adds to it.
- **Staff Level Improvements:** Know **RMSNorm** (used by Llama): it drops mean-centering and the bias, computing `x / RMS(x) · γ`, which is cheaper. Know pre-norm vs post-norm: most modern LLMs use pre-norm for training stability. Norm layers are commonly computed in higher precision (for example FP32) even in BF16 models for numerical stability, and because they are memory-bandwidth-bound, inference engines commonly fuse them with neighboring operations.

#### 4. What is Multi-Head Self-Attention? Why use several smaller heads instead of one big head?

- **My Answer:** Multi-Head Self Attention is based on two concepts. The original concept is still the one based on Query, Key and Value. We take it to the next level with multi-head attention by having more than one head. If the embedding dimension is d, we can have h heads. Each head has a dimension of d / h. The overall math remains the same but each head is free to specialize and learn its own patterns. All of the head computations happen in parallel.
- **Improvements:** The structure is right (`h` heads, `d_head = d / h`, parallel, free to specialize), but the answer does not yet say what Q, K and V do or how the heads are recombined. Each token is projected into a Query (what it looks for), a Key (what it offers for matching) and a Value (the information it passes on). A token's output is a weighted average of Value vectors, with weights from `softmax(Q·Kᵀ / √d_head)` plus the causal mask. Each head has its own W_Q, W_K, W_V, and the head outputs are concatenated and mixed by W_O. Also, splitting into heads adds no parameters: attention has `4·d²` parameters per layer regardless of `h`, and each head reads the full `d_model` input. Specialization is empirically observed, not guaranteed. Lesson 1.6 unpacks Q/K/V with a numeric example.
- **Staff Level Improvements:** The attention score matrix is `T × T` per head, so compute and memory grow **quadratically** with sequence length (FlashAttention, Module 2, avoids materializing it). Modern models use **GQA**, with fewer K/V heads than query heads, to shrink the KV cache. KV cache per token = 2 (K and V) × layers × kv_heads × d_head × bytes. For Llama 3 8B in FP16: 2 × 32 × 8 × 128 × 2 bytes = **128 KiB per token**, so an 8k-token context is about **1 GiB per sequence**. With full MHA (32 K/V heads) it would be 4× larger.

#### 5. What is the Feed-Forward Network? Why isn't attention alone enough?

- **My Answer:** After Attention allows each token to mix information from other relevant tokens which corresponds to linear transformations, we need to add in a bit of non-linearity to encode complex conditions like if/else or and which cannot be done through linear transformations. We add in a non-linearity using FFNs which use a non-linear activation function like ReLU to achieve this.
- **Improvements:** Correct. Two precisions. Attention does contain one non-linearity, the softmax, but it only decides *how much* to take from each token; the vectors being mixed are linear projections. So attention routes information between tokens but is weak at computing new features within a token. Also, without a non-linearity, stacked layers collapse into a single matrix (`W2·W1·x`), so depth would add nothing. The FFN is **position-wise**: it expands `d_model` to about `4 × d_model` and projects back, applied to each token independently. ReLU is the classic activation; modern models use GELU or gated SwiGLU.
- **Staff Level Improvements:** The FFN holds about two-thirds of each layer's parameters (8d² vs 4d² in the classic design) and most of a layer's weight-related compute. **MoE** replaces the FFN with many expert FFNs plus a router: large total parameters, few active per token. During decode the FFN needs no cache because it is per-token, but its weights must be read from memory for every generated token, which is a big reason decode is memory-bandwidth-bound (Module 2).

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
- [Lesson 1.6 - Self-Attention: Q, K, V and Causal Masking](#lesson-16---self-attention-q-k-v-and-causal-masking)
- [Lesson 1.7 - From Logits to the Next Token](#lesson-17---from-logits-to-the-next-token)
- [Module 1 - Interview Wrap-up](#module-1---interview-wrap-up)

## The Big Picture

Lessons 1.1 to 1.7 each cover one stage of this pipeline. The table below the diagram shows the shape of the data leaving each stage.

```mermaid
flowchart LR
    A["Text prompt"] --> B["Tokenizer<br/>(Lesson 1.2)"]
    B --> C["Token IDs"]
    C --> D["Embedding lookup<br/>+ position information<br/>(Lesson 1.3)"]
    D --> E["Transformer layers × N<br/>(Lessons 1.4 to 1.6)<br/>each layer: Norm → Attention → Add,<br/>then Norm → FFN → Add"]
    E --> F["Final norm +<br/>output layer<br/>(Lessons 1.3, 1.5 and 1.7)"]
    F --> G["Logits over the vocabulary"]
    G --> H["Decoding<br/>(greedy / sampling)<br/>(Lessons 1.1 and 1.7)"]
    H --> I["Next token"]
    I -. "append to sequence" .-> C
```

| Stage | Lesson | Shape of what leaves the stage |
| :--- | :--- | :--- |
| Tokenizer | 1.2 | `[seq_len]` token IDs |
| Embedding lookup + position | 1.3 | `[seq_len, d_model]` |
| Transformer layers × N | 1.4, 1.5, 1.6 | `[seq_len, d_model]` (every layer keeps the same shape; inside attention, Q/K/V are `[seq_len, d_head]` and the weights are `[seq_len, seq_len]`) |
| Final norm + output layer | 1.3, 1.5, 1.7 | `[seq_len, vocab_size]` logits (at inference only the last row is needed) |
| Decoding | 1.1, 1.7 | one token |

---

## Lesson 1.1 - What exactly is an LLM?

An LLM is fundamentally a **next-token-prediction machine**. It does not generate an entire paragraph in a single operation; instead, it predicts the next token, appends it to the existing sequence, and repeats this process iteratively.

At each step the model produces a probability distribution over the vocabulary, and a **decoding strategy** (greedy, temperature, top-k, top-p) selects the next token from it. Lesson 1.7 covers these strategies in detail.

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
- **Staff Level Improvements:** The output (unembedding) layer is another matrix with `vocab × embedding_dim` numbers unless its weights are tied to the input embeddings (in which case it is the transpose of the same matrix; Lesson 1.7 covers this). This is why vocabulary size affects model size twice.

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

> **Note:** This diagram shows the **pre-norm** layout used by most modern LLMs: normalize, run the sub-layer, then add the result back to the untouched input (the "+" circle). The original Transformer used **post-norm**, which adds first and then normalizes. Lessons 1.5 and 1.6 explain each piece in detail.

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

**Shapes during generation.** The prompt is processed once as the full `[seq_len, d_model]` matrix (prefill). Because of causal masking, existing rows do not change when a token is appended, so decode pushes only the new token's row, `[1, d_model]`, through the blocks. Its attention reads the previously computed Keys and Values from the **KV cache** (Module 2). Only the last row of the final output goes through a final norm and the output (unembedding) layer to produce next-token logits (Lesson 1.7 covers what happens next).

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

1. **Gradient flow.** `∂y/∂x = I + ∂F/∂x`. The identity term gives gradients a direct path to early layers. Without it, a gradient shrunk by 0.9× per layer (an illustrative number) over 96 layers becomes 0.9⁹⁶ ≈ 4×10⁻⁵, so the early layers barely learn. The subsection below explains why gradients shrink at all.
2. **Easier learning.** A layer only has to learn a *correction*. If `F ≈ 0`, the layer is a harmless no-op.
3. **Information preservation.** Without a residual, `F` would have to rebuild everything useful about `x` itself.

Caveats: "kept" does not mean "untouchable" (a later edit can partly cancel earlier content), and edits are not independent (`e2` is computed from `x1`, not `x0`).

**Why does the gradient shrink in the first place?** Training uses backpropagation, which applies the chain rule. The gradient reaching layer 1 is the gradient at the top multiplied by **one factor per layer** in between. Each factor says how much a small change at that layer's input shows up at its output: below 1 shrinks the signal, above 1 amplifies it. With 96 factors multiplied together, a small consistent deviation from 1 compounds exponentially, like compound interest:

| Factor per layer | After 96 layers | Result |
| ---: | ---: | :--- |
| 0.90 | 4×10⁻⁵ | vanishing: early layers barely learn |
| 0.95 | 0.007 | still vanishing |
| 1.00 | 1 | ideal, but a knife edge |
| 1.05 | 108 | exploding: unstable training |

Plain deep stacks tend to land below 1 because activations squash signals (sigmoid's slope is at most 0.25, ReLU's slope is 0 for negative inputs) and a saturated softmax has a near-zero slope. The 0.9 above is illustrative, not a measured value for any real model.

A residual changes the factor of a layer from `∂F/∂x` to **`1 + ∂F/∂x`**. If the edit's own factor is small, say 0.01, the product over 96 layers is 1.01⁹⁶ ≈ 2.6 instead of about 10⁻⁵. Expanding the product `(1 + J₁)(1 + J₂)...` also shows a pure "1" path that skips every layer, which is the direct phone line from the output back to the input.

> **Note:** Residuals do not make training perfect. Post-norm Transformers still need careful learning-rate warmup, which is part of why pre-norm became the default. Real models also rely on LayerNorm, careful initialization, and smoother activations like GELU, so their per-layer factors are rarely as bad as 0.9.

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

Each token's output is a **weighted average of Value vectors**, with weights from how well its Query matches the other tokens' Keys. (Lesson 1.6 works through this with numbers. In the diagram below, `T` stands for `seq_len`.)

```mermaid
flowchart LR
    X["Normed x<br/>[T, d_model]"] --> Q["x · W_Q gives Q<br/>[T, d_model]"]
    X --> K["x · W_K gives K<br/>[T, d_model]"]
    X --> V["x · W_V gives V<br/>[T, d_model]"]
    Q --> S["Split into h heads<br/>each [T, d_head],<br/>d_head = d_model / h"]
    K --> S
    V --> S
    S --> H["Each head runs attention<br/>in parallel"]
    H --> C["Concatenate heads<br/>[T, d_model]"]
    C --> O["· W_O gives output<br/>[T, d_model]"]
```

**Why multiple heads.** Each head has its own W_Q, W_K, W_V. (The diagram draws them as one `[d_model, d_model]` matrix per projection: the `h` per-head matrices placed side by side, so a single multiplication computes every head's Q, and "Split into h heads" cuts the result into `h` slices of `d_head` columns.) Each head then attends independently, so different heads can specialize (local syntax, coreference such as `it → server`, delimiter matching in code). The total cost stays about the same as one wide head. Specialization is an empirical observation, not a guarantee, and some heads are redundant.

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

---

## Lesson 1.6 - Self-Attention: Q, K, V and Causal Masking

Lesson 1.5 said attention "builds each token's output as a weighted average of Value vectors". This lesson shows exactly how those weights are computed, with numbers you can follow by hand.

### The idea: a soft lookup

Think of searching a library:

- **Query:** what you are searching for.
- **Key:** the label on each book, used for matching.
- **Value:** the content of each book.

A normal lookup returns one book. Attention is a **soft lookup**: it scores how well your query matches every key, then returns a *blend* of all the values, weighted by those scores. "Self"-attention means Q, K and V all come from the same sequence.

### Where Q, K and V come from

Every token's vector is projected three ways, using three learned weight matrices. `T` is the number of tokens in the sequence (`seq_len` in Lesson 1.5). The shapes are easy to mix up, so here they are for **one head**:

| Object | Shape | Meaning |
| :--- | :--- | :--- |
| `X` | `[T, d_model]` | one row per token (`d_model` is 4,096 or 512 in real models); in a pre-norm block this is the normalized `Norm(x)` from Lesson 1.5 |
| `W_Q`, `W_K`, `W_V` | **`[d_model, d_head]`** | learned weights, with **no `T` in them** |
| `Q`, `K`, `V` | `[T, d_head]` | the **outputs** of `X · W` |

```text
Q = X · W_Q       K = X · W_K       V = X · W_V
[T, d_model] · [d_model, d_head] = [T, d_head]
```

The inner dimensions match, so the product works. The weights are the same for every token, so they do not depend on the sequence length. This matches Lesson 1.5: per head, `W_Q` is `[4096, 128]`, and all 32 heads together form the `[4096, 4096]` matrix. Lesson 1.5's attention diagram draws the fused form (the `x · W_Q` box followed by "Split into h heads"): one `[d_model, d_model]` multiplication computes every head's Q at once, and the result is then split into heads. Per head, it is the same computation sliced into `[d_model, d_head]` pieces.

**Why three separate projections instead of using `x` directly?**

- **Different jobs.** "What I'm looking for" (Q), "what I advertise for matching" (K) and "what I hand over if chosen" (V) are different things. What makes a token easy to find need not be what it should contribute.
- **Asymmetry.** `Q_i · K_j ≠ Q_j · K_i`, so "`sat` looks for its subject" does not force "`cat` looks for its verb". With raw `x` the score `x_i · x_j` would be symmetric, and a token would tend to match itself best.

### From Q, K, V to the output

```text
Attention(Q, K, V) = softmax( Q·Kᵀ / √d_head + causal_mask ) · V
```

```mermaid
flowchart LR
    X["X<br/>[T, d_model]"] --> Q["Q = X·W_Q<br/>[T, d_head]"]
    X --> K["K = X·W_K<br/>[T, d_head]"]
    X --> V["V = X·W_V<br/>[T, d_head]"]
    Q --> S["scores = Q·Kᵀ<br/>[T, T]"]
    K --> S
    S --> SC["divide by √d_head"]
    SC --> M["causal mask<br/>(−∞ above the diagonal)"]
    M --> SM["softmax on each row<br/>= weights [T, T]"]
    SM --> O["weights · V<br/>= output [T, d_head]"]
    V --> O
```

Three words are easy to blur, so keep them apart:

| Name | What it is | Shape |
| :--- | :--- | :--- |
| **Scores** | raw match strengths `Q·Kᵀ` (row = whose query, column = which key) | `[T, T]` |
| **Weights** | scores after scaling, masking and softmax; each row sums to 1 | `[T, T]` |
| **Output** | the weights blending the Value vectors | `[T, d_head]` |

All `h` heads are then concatenated to `[T, h · d_head] = [T, d_model]` and multiplied by `W_O [d_model, d_model]`, so the result has the same shape as the input.

### Worked example: "The cat sat"

One head, `d_model = 4`, `d_head = 2`. The numbers are hand-picked for illustration; a real model learns the weights from data.

**Step 0: the projections.** The embeddings are simplified so the arithmetic is easy.

```text
X  [3, 4]                    W_Q [4, 2]     W_K [4, 2]     W_V [4, 2]
The  [0, 0, 0, 1]           row1 [0, 2]    row1 [1, 1]    row1 [1, 1]
cat  [0, 1, 1, 0]           row2 [0, 0]    row2 [0, 0]    row2 [0, 2]
sat  [1, 0, 0, 0]           row3 [1, 1]    row3 [0, 2]    row3 [0, 2]
                            row4 [1, 0]    row4 [1, 0]    row4 [2, 0]
```

Multiplying a row vector by `W` adds up the rows of `W` selected by its non-zero entries. For `cat` = `[0, 1, 1, 0]` that is rows 2 and 3:

```text
Q_cat = [0,0] + [1,1] = [1, 1]      K_cat = [0,0] + [0,2] = [0, 2]      V_cat = [0,2] + [0,2] = [0, 4]
```

Doing this for all three tokens gives:

| Token | Q | K | V |
| :--- | :---: | :---: | :---: |
| The | [1, 0] | [1, 0] | [2, 0] |
| cat | [1, 1] | [0, 2] | [0, 4] |
| sat | [0, 2] | [1, 1] | [1, 1] |

A token's embedding has `d_model` numbers; each projection compresses it to `d_head` numbers.

**Step 1: scores = Q·Kᵀ** (row = whose query, column = which key). For example, `Q_sat · K_cat = [0,2]·[0,2] = 4`.

```text
          The  cat  sat
The     [  1    0    1 ]
cat     [  1    2    2 ]
sat     [  0    4    2 ]
```

**Step 2: scale** by `√d_head = √2 ≈ 1.414`:

```text
[ 0.71  0.00  0.71 ]
[ 0.71  1.41  1.41 ]
[ 0.00  2.83  1.41 ]
```

**Step 3: causal mask.** Set everything above the diagonal to −∞:

```text
[ 0.71    −∞    −∞ ]
[ 0.71  1.41    −∞ ]
[ 0.00  2.83  1.41 ]
```

**Step 4: softmax each row** (e^−∞ = 0). Row 3 for `sat`: e⁰ = 1.00, e^2.83 = 16.92, e^1.41 = 4.11, total 22.03.

```text
          The    cat    sat
The     [1.000  0.000  0.000]
cat     [0.330  0.670  0.000]
sat     [0.045  0.768  0.187]      each row sums to 1
```

**Step 5: output = weights · V.** For `sat`:

```text
0.045·[2,0] + 0.768·[0,4] + 0.187·[1,1] = [0.28, 3.26]
```

Roughly 77% of the new `sat` vector comes from `cat`'s Value, so `sat` has absorbed "who is sitting". In the same way, `The` gets exactly `[2, 0]` (only itself), and `cat` gets `[0.66, 2.68]`. This `[0.28, 3.26]` is one head's output. After concatenation and `W_O` it is **added** to `sat`'s residual stream as an edit (Lesson 1.5), not used as a replacement.

### Why divide by √d_head?

Two facts explain it.

**Fact 1: bigger vectors give bigger dot products, even when nothing is more relevant.** A dot product is a sum of `d_head` small products, some positive and some negative:

```text
q · k = q₁k₁ + q₂k₂ + … + q_d·k_d
```

Think of flipping a coin `d` times and adding +1 or −1. The heads and tails mostly cancel, and you end up about **√d** away from zero, not `d`. If the entries of `q` and `k` are roughly independent with a typical size of about 1, the scores have a standard deviation of `√d_head`:

| d_head | Typical size of a score |
| ---: | ---: |
| 2 | ~1.4 |
| 100 | ~10 |
| 128 | ~11.3 |

**Fact 2: softmax cares about the size of the numbers, not only their order.** Both rows below have the same ranking:

```text
softmax([ 1,  2,  3]) = [0.09, 0.245, 0.665]             a blend: all three tokens contribute
softmax([10, 20, 30]) = [0.000000002, 0.0000454, 1.0]    one-hot: winner takes all
```

**Put together.** With `d_head = 128`, a raw score row might be `[-12, 15, 3]`:

| | Scores | Softmax weights |
| :--- | :--- | :--- |
| Without scaling | `[-12, 15, 3]` | `[0.000000000002, 1.0, 0.000006]` |
| Divided by √128 = 11.3 | `[-1.06, 1.33, 0.27]` | `[0.064, 0.695, 0.241]` |

**Why a one-hot softmax is a problem:**

1. **No blending.** Attention is meant to mix information from several tokens. A saturated softmax collapses to copying one token.
2. **No learning signal.** The softmax slope is `p(1 − p)`. For the blended row (`p = 0.665`) it is **0.223**; for the saturated row (`p ≈ 1`) it is **0.0000454**, about 5,000× smaller. The gradient is nearly zero, so the model cannot learn to move its attention (the same vanishing-gradient effect as in Lesson 1.5).

**Why √d_head and not another number.** The typical score size grows like √d, so dividing by exactly that puts the scores back at about ±1 whatever the head width. Dividing by `d` would over-correct, squash every score toward 0, and give nearly uniform weights, so the model could not focus on anything.

A simulation with random vectors and 10 keys shows the effect:

| d_head | Score std, no scaling | Avg largest weight, no scaling | Avg largest weight, with ÷√d_head |
| ---: | ---: | ---: | ---: |
| 2 | 1.4 | 0.37 | 0.29 |
| 16 | 4.1 | 0.74 | 0.32 |
| 128 | 11.4 | 0.90 | 0.32 |

> **One-line summary:** wider heads mean bigger dot products; softmax turns big numbers into a one-hot pick with a flat gradient; dividing by √d_head cancels the growth, so attention stays blendable and trainable at any head width. In the toy example `d_head = 2`, so the divisor is only 1.41 and the effect is mild.

### Causal masking

- **Why:** training predicts the next token at *every position at once*. If position *i* could see token *i+1*, it would just copy the answer. The mask makes parallel training behave like left-to-right generation.
- **How:** add −∞ to the above-diagonal scores **before** softmax, so those weights become exactly 0 and the rest still sum to 1. Zeroing after softmax would leave rows that do not sum to 1.
- **Consequence:** row *i* depends only on tokens ≤ *i*, so earlier rows never change when a token is appended. That is the reason a KV cache works (Lesson 1.5).
- The ✓/✗ table in Lesson 1.4 shows exactly which cells of this matrix stay non-zero. BERT-style encoders use no mask.

### Things to carry forward

- **Position:** the toy example ignores position. With additive position embeddings (Lesson 1.3), position is already inside `X`. With **RoPE**, Q and K are rotated by a position-dependent angle after the projection and just before `Q·Kᵀ`, so the scores depend on how far apart two tokens are.
- **Multi-head:** the example is one head. A real layer runs `h` heads, each with its own W_Q, W_K, W_V and its own `[T, T]` weight matrix, then concatenates them and applies W_O.
- **Cost:** each head builds a `T × T` score matrix. At `T = 8,192`, that is 67M entries per head, or 2.1B across 32 heads per layer, which is about 4.3 GB per layer in FP16 if stored naively. That is why FlashAttention (Module 2) computes it in tiles, and why attention cost grows quadratically with context length.

---

### Knowledge Checkpoint

#### 1. In your own words, what do Query, Key and Value represent? Why use three separate projections instead of using the token's vector directly?

- **My Answer:** Query - What is the token looking for? Key - What does the token offer for matching? Value - What does the token offer if chosen? We need three separate projections from the token as each do a different job.
- **Improvements:** Correct. The three roles are exactly right. The "different jobs" point has two concrete payoffs. First, **asymmetry**: with separate `W_Q` and `W_K`, `Q_i · K_j ≠ Q_j · K_i`, so "`sat` looks for its subject" does not force "`cat` looks for its verb". Using the raw vector would give a symmetric score `x_i · x_j`, and a token would tend to match itself best. Second, **decoupling**: what makes a token easy to *find* (Key) does not have to be what it *hands over* (Value). The projections are learned, so these roles emerge from training and are not hand-designed.
- **Staff Level Improvements:** Only **K and V** are cached, not Q. A past token's Query is used once, when that token is processed, and never needed again, which is why it is called the KV cache. The cache is the expensive part of serving, so GQA/MQA shares K and V across groups of query heads (Lesson 1.5). Also, in the scores `Q·Kᵀ = X · W_Q · W_Kᵀ · Xᵀ` only the product `W_Q · W_Kᵀ` matters, which is the single learned "what matches what" relation of a head.

#### 2. Walk through the steps from Q, K, V to the attention output. What is the shape of the score matrix for `T` tokens, and what does each row and column mean?

- **My Answer:** First, we compute matrices W_Q, W_K and W_V from the training data. In a multi-head model, each model has its own matrix projections. We then derive matrices Q, K and V by doing a dot product on the token matrix X. Then we do a dot product of Q with K Transpose. Scale the numbers by square of the number of heads, apply causal masking to compute the weight matrix. The weight matrix is then multipled with V to get the blended scores.

  X = [T, d], W_Q, W_K, W_V = [d, d_head], Q, K, V = [T, d_head]. The weight matrix  after scaling and causal masking is [T, T]. When the weight matrix is multipled by V to compute the blended scores we get [T, d_head] again. Row represent the query and the column represents the key.
- **Improvements:** All the shapes are right (`X [T, d_model]`, `W [d_model, d_head]`, `Q/K/V [T, d_head]`, weights `[T, T]`, output `[T, d_head]`), and so is "row = query, column = key". Weight row *i* is a distribution over the keys *j ≤ i*. Corrections:
  1. **The scaling is wrong.** You divide by **√d_head**, the square root of the head's *dimension*, not by the square of the number of heads. These are two different quantities: `h` is how many heads there are, `d_head` is how many numbers each head's vectors have. What makes scores grow is the number of terms summed in each dot product, which is `d_head`.
  2. **A step is missing: softmax.** The order is scores, then scale, then mask, then **softmax**, then weights. Scaling and masking alone leave raw scores with −∞ in them. Softmax is what turns each row into weights that sum to 1.
  3. **Precision on wording.** `W_Q`, `W_K`, `W_V` are learned parameters (random at the start, tuned by gradient descent), not computed from the training data directly. "Each model" should be "each head". `X · W` is a matrix multiplication (many dot products at once). And the final result is a blend of **Value vectors**, not "scores". Scores are the raw `Q·Kᵀ` numbers; the weights come after softmax; the output is `weights · V`.
- **Staff Level Improvements:** The scores `Q·Kᵀ` cost `O(T² · d_head)` per head and `O(T²)` memory if stored, which is why **FlashAttention** (Module 2) computes them in tiles with an online softmax and never writes the `T × T` matrix to GPU memory. During **decode**, only the new token's query `[1, d_head]` is compared with the cached keys `[T, d_head]`, so each step costs about `O(T)` per head and is dominated by reading the KV cache from memory. In practice the three projections run as one fused matrix multiplication, and scaling and masking are fused into the attention kernel.

#### 3. Why do we divide by `√d_head`? What goes wrong without it?

- **My Answer:** Without scaling the numbers, applying softmax on large values can lead to one-hot winner instead of blending information from other tokens.
- **Improvements:** Correct, and that is the symptom. Two parts are missing. **The cause:** a dot product sums `d_head` terms, and with roughly independent unit-size entries its typical size is `√d_head`, so wider heads give larger scores for no reason related to relevance. **The consequence for training:** a saturated softmax has a near-zero gradient (slope `p(1−p)` of 0.0000454 instead of 0.223 in the example above), so the model cannot learn to move its attention. Dividing by `√d_head` cancels the growth exactly; dividing by `d` would over-correct and give almost uniform attention.
- **Staff Level Improvements:** The `√d_head` rule assumes unit-variance Q and K entries, which is only true near initialization. During training `W_Q` and `W_K` can grow, so attention logits can still blow up and destabilize training. Some recent models add **QK-norm**, normalizing Q and K before the dot product, to keep logits bounded. Separately, implementations subtract each row's maximum before exponentiating so large scores do not overflow in low precision, and many keep softmax in FP32. That fixes the arithmetic, not the saturation: saturation is a property of the values, so scaling is still needed.

#### 4. What is the causal mask, why is it applied before softmax, and what would go wrong in training without it?

- **My Answer:** In a decoder only architecture, the model should only look at tokens before it and itself. If it already knows what the next token is, then it can copy the value without any actual learning. We use causal masking by setting all values above the primary diagonal in the matrix to −∞. Softmax then converts such entries to a 0.
- **Improvements:** Correct. "It can copy the value without any actual learning" is the core reason, and your mechanism is right. Three additions. First, the mask covers the cells *strictly* above the main diagonal; the diagonal itself stays, because a token may attend to itself. Second, you did not say why the mask goes **before** softmax. With −∞ before softmax the masked weights are exactly 0 (e^−∞ = 0) and the remaining weights still sum to 1. Zeroing after softmax would leave rows summing to less than 1, which is no longer a valid blend unless you renormalize. Third, the damage is a **train/inference mismatch**: without the mask, training loss would look excellent because every position can read its answer, but at generation time the future tokens do not exist, so the model would produce garbage.
- **Staff Level Improvements:** The mask is what lets one forward pass train `T` next-token predictions in parallel (one loss term per position), which is a big reason Transformers train faster than RNNs. It also gives the KV-cache property: row *i* depends only on tokens ≤ *i*, so earlier rows never change as tokens are appended. Know the variants: **padding masks** for batches of different lengths, **sliding-window** masks that limit how far back a token looks, **prefix** masks (bidirectional over a prompt prefix, causal afterwards), and **document masks** when several documents are packed into one training sequence. Efficient kernels do not build the mask as a matrix: causal FlashAttention simply skips tiles that lie entirely above the diagonal, which roughly halves the work.

#### 5. In the worked example, why is the weight row for `The` exactly `[1, 0, 0]`? What would that row look like without the mask, and what does the `sat` row tell you?

- **My Answer:** It would look like this - [ 0.71  0.00  0.71 ]. 77% of the new sat vector comes from cat's value.
- **Improvements:** The `sat` part is exactly right: the weight on `cat` is 0.768, so 77% of the new `sat` vector comes from `cat`'s Value. The full row `[0.045, 0.768, 0.187]` says `sat` mostly attends to its subject `cat`, a little to itself (18.7%) and barely to `The` (4.5%). Two things to fix. **(1)** The first question was not answered directly. After the mask, `The` can see only itself, so its row is `[0.71, −∞, −∞]`, and softmax gives `e^0.71 / (e^0.71 + 0 + 0) = 1`. A softmax over a single visible entry is always 1, whatever its score, so the first token's row is always `[1, 0, 0]` and its output is exactly its own Value, `[2, 0]`. **(2)** `[0.71, 0.00, 0.71]` is the scaled **scores** row, not the weights, because softmax has not been applied yet. A quick check: weights must sum to 1, and 0.71 + 0 + 0.71 = 1.42. Applying softmax gives e^0.71 = 2.03, e^0 = 1, e^0.71 = 2.03, total 5.06, so the unmasked row is **`[0.401, 0.198, 0.401]`**. Without the mask, `The` would take 40% of its output from `sat`, a token that comes *after* it. That is exactly the leak the mask prevents.
- **Staff Level Improvements:** The first token's row is always `[1, 0, ...]`. More generally, because softmax weights must sum to 1, a head always has to put its attention somewhere, even when nothing is relevant. Trained models often dump a lot of attention on the first token (an **attention sink**). The StreamingLLM technique exploits this: keep the first few tokens' K/V plus a sliding window of recent ones, so the KV cache stays bounded without the model breaking. Also remember that the `[0.28, 3.26]` result is one head's output; after concatenation and `W_O` it is added to the residual stream as an edit, and real attention patterns are spread across many heads and layers rather than being this crisp.

---

## Lesson 1.7 - From Logits to the Next Token

Lessons 1.3 to 1.6 produced a hidden state for every token. This lesson covers the last stage: turning that into one chosen token, which closes the generation loop from Lesson 1.1.

### Hidden state to logits

The `[T, d_model]` matrix that comes out of a Transformer block, one row per token, is called the **hidden states**. It is "hidden" because it is internal: it is neither the input (token IDs and embeddings) nor the output (logits over the vocabulary). Every block takes one in and returns one, so there is a set of hidden states after each layer (the residual stream from Lesson 1.5). Each row holds the token's meaning plus the context attention gathered from the tokens before it (Lesson 1.6).

After the last block, one more **final norm** rescales each row, the same kind of norm used inside the blocks. It is a separate step and does not define what hidden states are. (Hugging Face's `last_hidden_state` is this final matrix after the norm, which is why the two get mixed up.)

The **unembedding matrix** `W_U` then turns each of those rows into one score per vocabulary token. In the equation below, `hidden` means the last hidden states after the final norm:

```text
logits = hidden · W_U      [T, d_model] · [d_model, vocab_size] = [T, vocab_size]
```

A **logit** is one raw, unnormalized score per vocabulary token. It can be negative or any size. Three different objects are easy to confuse here:

| Object | Shape | What it is |
| :--- | :--- | :--- |
| Embedding matrix `E` | `[vocab_size, d_model]` | learned **weights**, used at the input (Lesson 1.3) |
| Unembedding matrix `W_U` | `[d_model, vocab_size]` | learned **weights**, used at the output; with tied weights `W_U = Eᵀ` |
| Logits | `[T, vocab_size]` | **computed values** from one forward pass, not stored weights |

`W_U` has `vocab × d_model` numbers (about 525M for Llama 3 8B). Many frameworks store it as `[vocab_size, d_model]` and multiply by its transpose, which is why you also see it written that way. The logits are just `vocab_size` numbers per token.

A tiny example with `d_model = 4` and a 3-token vocabulary. Each logit is the dot product of the hidden vector with one column of `W_U`, so a token scores high when the hidden vector points the same way as that token's column (the same "dot product measures match" idea as `Q·K` in Lesson 1.6):

```text
hidden (last row) = [1, 2, 0, -1]

W_U [4, 3]:          mat  floor  moon
                  [   2     1     0 ]
                  [   1     1     0 ]
                  [   0     0     1 ]
                  [   0     0     1 ]

logit(mat)   = 1·2 + 2·1 + 0·0 + (−1)·0 = 4
logit(floor) = 1·1 + 2·1 + 0·0 + (−1)·0 = 3
logit(moon)  = 1·0 + 2·0 + 0·1 + (−1)·1 = −1
```

**Which rows matter?** Row *i* of the logits is the model's prediction for the token that comes **after** position *i*, given tokens up to *i* (the causal mask guarantees it saw nothing later). For `The cat sat`:

| Row | Position's token | Row predicts the token after | Known already? |
| :--- | :--- | :--- | :--- |
| 1 | The | "The" | yes, it is `cat` |
| 2 | cat | "The cat" | yes, it is `sat` |
| 3 | sat | "The cat sat" | **no**, this is the one we need |

At generation time only the **last row** is useful, because the other rows predict tokens we already have. The earlier tokens were *given* (typed by the user or sampled earlier), not predicted. The other rows are used in three places:

- **Training:** each row is compared with the actual next token, giving `T` loss terms from one forward pass.
- **Scoring text** (Module 6): evaluation harnesses read all rows to compute how likely the model finds a sequence (perplexity, multiple-choice scoring).
- **Speculative decoding** (Module 2): a big model checks several drafted tokens in one pass by reading several rows.

Inference engines compute only the last row. For Llama 3 8B and an 8,192-token prompt, logits for every position would be 8,192 × 128,256 ≈ 1.05 billion numbers (about 4.2 GB in FP32); the last row is 128,256 numbers (about 0.5 MB).

### Logits to probabilities

This is the same softmax as in attention (Lesson 1.6). Take `The cat sat on the ___`:

| Token | Logit | Probability |
| :--- | ---: | ---: |
| mat | 4.0 | 0.649 |
| floor | 3.0 | 0.239 |
| sofa | 2.0 | 0.088 |
| roof | 0.5 | 0.020 |
| moon | −1.0 | 0.004 |

Only the **differences** between logits matter. One logit point is a factor of e ≈ 2.72 in probability: `mat` and `floor` differ by exactly 1 point, and 0.649 / 0.239 = 2.72. Implementations subtract the largest logit before exponentiating, because `exp(1000)` overflows but the shifted values do not. The log of a token's probability (`ln 0.649 = −0.432`) is what APIs report as a **logprob**.

### Choosing a token

- **Greedy:** always take the highest-probability token. Deterministic, but it can be dull and repetitive, and it can loop. Good for extraction, code and tool calls.
- **Sampling:** draw a token at random according to the probabilities. This gives variety, but a 128k-token vocabulary has a long tail of junk tokens. Each is tiny, but the tail adds up over hundreds of steps and can derail the text.

The knobs below reshape or trim the distribution before sampling.

### Temperature

Divide the logits by `T` **before** the softmax:

| Token | T = 0.5 | T = 1 | T = 2 |
| :--- | ---: | ---: | ---: |
| mat | 0.866 | 0.649 | 0.448 |
| floor | 0.117 | 0.239 | 0.272 |
| sofa | 0.016 | 0.088 | 0.165 |
| roof | 0.001 | 0.020 | 0.078 |
| moon | ≈ 0 | 0.004 | 0.037 |

- `T < 1` sharpens the distribution. As `T → 0` it becomes greedy (APIs implement "temperature 0" as plain argmax, since dividing by 0 is undefined).
- `T = 1` is the model's own distribution.
- `T > 1` flattens it. As `T → ∞` every token is equally likely.
- Temperature **never changes the ranking**, only the spread.

This is the same trick as `√d_head` in Lesson 1.6: dividing scores by a number to control how sharp a softmax is. `√d_head` is a fixed temperature on attention.

### Top-k and top-p

Temperature reshapes the distribution. Truncation cuts off the tail. Removed tokens get logit −∞ (the causal-mask trick again), and the rest is **renormalized** to sum to 1.

- **Top-k:** keep the `k` most likely tokens. With `k = 2`, `mat` and `floor` hold 0.649 + 0.239 = 0.888, so they renormalize to **[0.731, 0.269]**. The weakness is that `k` is fixed. When the model is confident (one token at 0.97), `k = 50` still admits 49 other tokens that carry the remaining 3%. When many continuations are reasonable, `k = 50` may cut off valid ones.
- **Top-p (nucleus):** keep the smallest set of tokens whose cumulative probability **reaches** `p`. With `p = 0.9`: `mat` 0.649, plus `floor` is 0.888 (still below 0.9), plus `sofa` is 0.976, so keep three. After renormalizing: **[0.665, 0.245, 0.090]**. The set size adapts to the shape: one or two tokens when the model is sure, many when it is not.

### Order matters

The usual pipeline is:

```text
logits → penalties / masks → ÷ temperature → softmax → top-k / top-p → renormalize → sample
```

Temperature runs before top-p, so it changes what the nucleus contains. With `p = 0.9` on our example:

- At `T = 0.5` the nucleus is `{mat, floor}` (0.866 + 0.117 = 0.983).
- At `T = 2` the nucleus is `{mat, floor, sofa, roof}` (0.963).

Engines differ slightly in the details, so check yours.

### The complete generation loop

```mermaid
flowchart TD
    A["Prompt tokens"] --> B["Prefill: all prompt tokens through the N blocks<br/>(builds the KV cache)"]
    B --> C["Last position's hidden state<br/>[1, d_model]"]
    C --> D["Final norm + unembedding<br/>logits [1, vocab_size]"]
    D --> E["Adjust logits<br/>(penalties, masks, ÷ temperature)"]
    E --> F["Softmax gives probabilities"]
    F --> G["Top-k / top-p filter<br/>+ renormalize"]
    G --> H["Sample one token"]
    H --> I{"EOS, stop sequence,<br/>or max tokens?"}
    I -- "Yes" --> J["Done"]
    I -- "No" --> K["Decode step: only the new token<br/>goes through the blocks, reading the KV cache"]
    K --> C
```

Every new token needs one full pass through all layers. Each pass reads all the model weights, which is why decode is limited by memory bandwidth (Module 2).

### Why this matters for agents

- **Constrained decoding.** To guarantee a tool call is valid JSON, the harness can set the logits of every token that would break the grammar to −∞ before softmax. This is the same masking idea as the causal mask, applied to the vocabulary.
- **Temperature 0 is not bit-exact.** Floating-point addition depends on the order of operations, and batching and GPU kernels can change that order, so identical prompts can still occasionally differ.
- **Per-step errors compound across an agent run.** At 99% reliability per step, a 50-step run succeeds about 0.99⁵⁰ ≈ 60% of the time. At 95% per step it is about 8%.

---

### Knowledge Checkpoint

#### 1. What are logits, where do they come from, and what is their shape? Why do we only need the last row at inference?

- **My Answer:** A logit is one raw, unnormalized score per vocabulary token. Computed as a matrix this matrix has dimension [T, vocab_size]. We only need the last token because that token's logit helps predict the next token.
- **Improvements:** The definition and the shape `[T, vocab_size]` are correct. Two parts of the question are only half answered. **Where logits come from:** they are the final hidden states `[T, d_model]` (after the final norm) multiplied by the unembedding matrix `W_U [d_model, vocab_size]`. They are computed values, not weights. **Why only the last row:** it is the row for the last *position*, and it is the only one that predicts a token we do not already have. Row *i* predicts the token after position *i*, so rows 1 to `T−1` predict tokens that were already given in the prompt. Saying the last token's logit "helps predict" the next token is right, but the other rows also predict the next token *for their own prefix*; they are just not needed during generation.
- **Staff Level Improvements:** The other rows are used elsewhere: training (one loss term per row), scoring text for evaluation (Module 6), and speculative decoding (Module 2), where one pass reads several rows to verify drafted tokens. Inference engines compute only the last row, which avoids a `T × vocab_size` tensor (about 4.2 GB in FP32 for an 8k prompt on Llama 3 8B). Training has the same memory problem, and training stacks commonly use fused or chunked cross-entropy so the full logits tensor is never materialized. The unembedding matrix is itself large: about 525M parameters for Llama 3 8B, and it is read in full on every decode step.

#### 2. What does temperature do mathematically? What happens at `T → 0` and at large `T`, and does it change which token is ranked first?

- **My Answer:** Temperature helps either sharpen or dull the normalized score. You take a T value and divide that over a logit score. Based on the task you want to do, you can go with a temperature of <1, =1 or >1. Once the score go through the division, you can then perform sampling using either top-k or top-p strategy.
- **Improvements:** The core is right: divide the logits by `T`, with `T < 1` sharpening and `T > 1` flattening. Four things to tighten. **(1)** Temperature is applied to the **logits, before softmax**, not to the "normalized score". This matters mathematically: dividing the *probabilities* by a constant and renormalizing gives back the same distribution, so it would do nothing. Inside the exponent, `softmax(z / T)`, it changes the spread. **(2)** A step is missing: after the division comes the **softmax**, and top-k/top-p then act on the probabilities. **(3)** Top-k and top-p are **filters** that decide which tokens are eligible, and the sampling is the final draw from what is left. They can also be combined, not only used as alternatives. **(4)** The question's other parts were not answered. As `T → 0` the distribution becomes greedy (argmax), `T = 1` is the model's own distribution, and as `T → ∞` it becomes uniform. Temperature never changes which token is ranked first, only how much probability the leader gets: in the example `mat` holds 0.866 at `T = 0.5` and 0.448 at `T = 2`, but it stays first in both.
- **Staff Level Improvements:** `softmax(z / T)` is the same idea as the `√d_head` division in attention: a divisor that controls how peaked a softmax is. Choosing `T` by task: low for code, extraction and tool calls; higher for brainstorming. Evaluation methods such as pass@k and self-consistency need `T > 0`, because `k` greedy samples would all be identical. Instruction-tuned models are typically more sharply peaked than base models, so the same `T` produces less visible variety. And "temperature 0" is implemented as argmax, but it is not guaranteed bit-exact across runs (batching and kernel order change floating-point results).

#### 3. How do top-k and top-p each work? Describe a situation where top-p behaves better than a fixed top-k.

- **My Answer:** Top-k sampling selects the top k tokens with the higest probablility post re-normalization. Top-p selects the top p tokens who cumulative probablity <= p. If one value in Top-k has a very high probability >= 95%, we still let in k-1 tokens that account for a very small fraction. This can lead to noise during sampling.
- **Improvements:** Your scenario is exactly the right weakness of top-k: when one token holds 95% or more, top-k still admits `k−1` low-probability tokens. Three fixes. **(1)** Top-k selects the `k` most probable tokens first and **then** renormalizes (renormalization comes after the selection, not before). **(2)** `p` in top-p is a **probability threshold, not a count of tokens**, so "the top p tokens" is not right. **(3)** The rule is cumulative probability **≥ p** (the smallest set that reaches `p`), not `≤ p`. With `≤ p`, a token already holding 0.97 would exceed `p = 0.9` by itself, and the set would be empty. In our example, `≤ 0.9` would keep only `mat` and `floor` (0.888); the correct rule adds `sofa` (0.976) to cross the threshold. You also stopped one step short of the question: in your confident case, top-p with `p = 0.9` keeps just that one token, so it adapts. In a flat distribution it keeps many tokens, where a fixed small `k` would cut valid ones.
- **Staff Level Improvements:** Tail noise compounds. If the junk tail holds 3% of the mass, a 100-token reply has a 1 − 0.97¹⁰⁰ ≈ **95%** chance of sampling at least one junk token somewhere. This is why truncation matters for long outputs and long agent runs. Know **min-p** (keep tokens whose probability is at least some fraction of the top token's), a newer adaptive alternative. Top-p needs the distribution sorted, which is a real per-step cost over a 128k vocabulary, and in batched serving each request can carry different `T`, `k` and `p`, so the sampler works per request.

#### 4. In what order are temperature, softmax, top-k/top-p, renormalization and sampling applied? Why does the order matter? (Use the `T = 0.5` versus `T = 2` example.)

- **My Answer:** Temperature -> softmax -> top-k/top-p -> renormalization -> sampling.
- **Improvements:** The order is correct and matches the pipeline in the lesson. The second half of the question, why the order matters, is not answered. Temperature runs before the filter, so it changes **which tokens the filter keeps**. With `p = 0.9`: at `T = 0.5` the distribution is sharp (`mat` 0.866, `floor` 0.117) and the nucleus is just `{mat, floor}`; at `T = 2` it is flat and the nucleus grows to `{mat, floor, sofa, roof}`. If you filtered first and applied temperature afterwards, the candidate set would be fixed by the `T = 1` distribution, and raising `T` could never bring back tokens that were already cut. Logit penalties and masks (for example constrained decoding) also come **before** temperature.
- **Staff Level Improvements:** Real implementations usually apply temperature, top-k and top-p as a chain of transformations on the logits (setting removed tokens to −∞) and run one softmax at the end, so the "renormalization" step happens automatically. Top-p still needs the probabilities internally to compute the cumulative sum. Details vary between engines (for example whether the filters see temperature-scaled or raw logits), so when results matter, check the engine's documented order.

#### 5. A tool-calling agent must emit valid JSON. How can decoding settings and constrained decoding help, and what do they still *not* guarantee?

- **My Answer:** Set the logits of every token that would break the grammar to −∞ before softmax.
- **Improvements:** Correct, and this is the core mechanism of constrained decoding. The question had three parts and the answer covers one. **Decoding settings:** low temperature or greedy decoding lowers the chance of sampling an unlikely token that breaks the format, but on its own it never *guarantees* valid output. **Constrained decoding:** the engine tracks where the output is in the grammar, works out which tokens are allowed next, and masks the rest to −∞, so a syntactically invalid token has probability exactly 0. **What it does not guarantee:** the JSON being *correct*. The model can still choose the wrong tool, wrong argument values or a path that does not exist, because the grammar only checks syntax. Output cut off by the max-token limit can still be incomplete JSON. And forcing the model away from the token it would have preferred can lower answer quality. The harness must still validate results and handle retries (Lesson 1.1).
- **Staff Level Improvements:** Grammars work on characters but the model emits multi-character tokens, so the engine has to handle tokens that cross grammar boundaries, and computing the allowed-token mask over a 128k vocabulary at every step is costly; engines precompute and cache masks per grammar state (libraries such as Outlines and XGrammar, and llama.cpp grammars, do this). Constraining the whole output can hurt reasoning, so a common pattern is to let the model write free-text reasoning first and constrain only the final structured part. Combined with per-step reliability compounding across an agent run (0.99⁵⁰ ≈ 60%), cutting the format-failure rate to zero removes one whole class of errors from the harness.

---

## Module 1 - Interview Wrap-up

Six interview-style questions that pull Lessons 1.1 to 1.7 together: explain, walk through, calculate, diagnose, and reason about trade-offs. The Staff Level Improvements preview Module 2 (inference) and Module 3 (agents) where that helps.

### Interview Questions

#### 1. Explain self-attention and Q/K/V to an engineer who knows databases but not ML. Cover what each of Q, K and V is for, the shapes involved, why we scale, and what the causal mask does.

- **My Answer:** Attention is the mechanism that allows tokens in the prompt/message to learn which other tokens are important and provide the relevant context to the model and help it predict the next appropriate token. We call it self-attention because everything that is required is inferred from the input itself. From the input token, we derive three matrices Q, K and V. Each of these matrices have their own responsibility (Q = What the token is searching for, K = What the token offers for matching, V = What the token offers if matched). From a DB perspective you can think of them as read optimized materialized views derived from a DB table.

  If the input X is of shape [T, d_model] then we have three learned matrics W_Q, W_K, W_V each of size [d_model, d_model]. We do a dot product to help generate the corresponding Q, K and V matrices of size [T, d_model]. This shape is for a single wide head. The projection matrices can be segmented or we can still do on matrix operation to generate the Q/K/V matrices at per head level if we are using multi-head attention.

  We scale the values so that softmax does not behave badly during training. The causual mask helps a token i, only look at information from earlier tokens
- **Improvements:** The roles of Q, K and V, the fused single-wide-head shape `[T, d_model]`, the note that the projections can be split per head, and the one-line purpose of the scale and the mask are all right. Five things to fix or add:
  1. **The central step is missing.** The answer defines the three ingredients but never says what attention does with them. The steps are: scores = `Q · Kᵀ` (`[T, T]`, every query against every key), divide by `√d_head`, add the causal mask, softmax each row into weights that sum to 1, then output = weights · `V`. Each token's output is a weighted blend of value vectors. The heads are then concatenated and mixed by `W_O`. An interviewer's next question would be "and then?".
  2. **The database analogy is close but loose.** A materialized view is a precomputed copy that returns exact rows. Q, K and V are recomputed from `X` on every forward pass using learned projections, and the lookup is *soft*: the query is compared with every key, and the result is a weighted average of all the values, not one row. A closer picture: Q is the search query, K is the index key of each row, V is the row payload, and softmax turns match scores into relevance weights.
  3. **"Self" is more specific than "inferred from the input".** It means Q, K and V are all computed from the *same* sequence `X`. In cross-attention (encoder-decoder models), Q comes from one sequence and K and V from another.
  4. **Scaling.** "Softmax does not behave badly" is the right instinct, but say why: dot products of `d_head`-dimensional vectors grow like `√d_head`, large scores push softmax toward one-hot, and a one-hot softmax has almost no gradient, so learning stalls. Dividing by `√d_head` keeps the scores at a stable size (Lesson 1.6).
  5. **Causal mask.** Token *i* sees tokens 1 to *i*, including itself. Mechanically, entries above the diagonal of the score matrix are set to −∞ before softmax, so their weights are exactly 0 and each row still sums to 1. The reason is that training on whole sequences in parallel must behave like left-to-right generation.
- **Staff Level Improvements:** A 30-second version you can say out loud:

  > Each token's vector is projected three ways: a query (what I am looking for), a key (what I offer for matching) and a value (what I hand over if chosen). Every query is dotted with every key to give a `[T, T]` score matrix, divided by `√d_head` so softmax does not saturate, masked so a token only sees itself and earlier tokens, and softmaxed into weights. Each token's output is the weighted sum of the value vectors. Several heads do this in parallel on slices of the vector, and `W_O` mixes their results.

  Then add the cost: the score matrix is `T × T` per head, so attention compute and memory grow with the square of the context length. FlashAttention computes the same result without writing the full `[T, T]` matrix to GPU memory, and GQA shares K and V across groups of query heads to shrink the KV cache (both Module 2).

#### 2. A user sends `The cat sat` to a decoder-only model. Walk through everything that happens until the next token is chosen. Name each stage and the shape of the data, and separate what runs once from what repeats.

- **My Answer:** At a high-level, we decide a few architectural choices like the number of transformer blocks and the vector embedding dimension (d_model)

  During the training phase, we need to first come up with the model parameters. This depends on each block's sub-layers

  1. Self-Attention - You need to learn W_Q, W_K, W_V
  2. Feed-Forward Neural Network - Provides non-linearity through weight matrices W1 and W2

  We first convert the input into token IDs and use the pre-learnt embedding matrix to get the vector representation for each token [1, d_model]. We then either encode positional information or skip if using techniques like RoPE and send the input through the transformer layers. Because of the need to perform residual addition the input and output for each block and sub-layer is essentially the same - It takes a [T, d_model] matrix as input and emits a [T, d_model] matrix as output.

  During inference, we try to predict the next token. The model's weights do not change in this phase. We keep trying to predict the next token until we hit the context window limit or the stop token is reached. In this case, we send the same [T, d_model] input through the model but only use the scores from the last row as that is the row that helps predict the next token. In this case, we take the output from the last block, go through another round of normalization and use the unembedding matrix [d_model, vocab_size] to emit the output matrix [T, vocab_size]. Based on the output strategy (Greedy or sampling) the output token is emitted and the process repeats again
- **Improvements:** The generation half is mostly right: a token-ID lookup into the embedding matrix, `[T, d_model]` in and out of every block (which is what makes residual addition possible), a final norm, the unembedding matrix `[d_model, vocab_size]`, using only the last row, a greedy-or-sampling choice, and a loop. Six things to fix or add:
  1. **Answer the question asked.** The first half of the answer describes training (choosing `d_model`, learning `W_Q/K/V`). The question was about one request through an already-trained model, where no weights change. Lead with the inference path.
  2. **RoPE does not skip position.** It applies position differently: instead of adding a position vector to the embedding, it rotates Q and K inside every attention layer (Lesson 1.3 and the RoPE note in Lesson 1.6). Either way, the model receives position information.
  3. **Block internals.** Each block is norm → attention → add → norm → FFN → add (pre-norm, Lesson 1.5). Attention also has `W_O`, and modern FFNs such as SwiGLU use three matrices rather than two.
  4. **"The same input each time" is the key thing to separate.** The prompt goes through once as a full `[T, d_model]` matrix (**prefill**), which fills the KV cache. After that, each step pushes only the *new* token's row `[1, d_model]` through the blocks (**decode**), reading the earlier tokens' K and V from the cache. Only the last row of logits is computed.
  5. **The step from logits to a token is missing.** The chain is logits → penalties/masks → ÷ temperature → softmax → top-k/top-p → renormalize → sample (Lesson 1.7). "Greedy or sampling" is the last choice in that chain, not all of it.
  6. **Stop conditions.** The context window is the model's hard limit, but generation usually stops earlier: the end-of-sequence token, a stop sequence, or the caller's `max_tokens`.
- **Staff Level Improvements:** A complete answer names the shape at each stage and separates what runs once from what repeats (`T = 3` for `The cat sat` in the Lesson 1.6 example):

  | Stage | Shape | When |
  | :--- | :--- | :--- |
  | Tokenize | `[T]` token IDs | once per prompt |
  | Embedding lookup (plus position, unless RoPE) | `[T, d_model]` | once per prompt |
  | N blocks, whole prompt (fills the KV cache) | `[T, d_model]` | once per prompt (**prefill**) |
  | N blocks, new token only | `[1, d_model]` | every step (**decode**) |
  | Final norm + unembedding, last row only | `[1, vocab_size]` | every step |
  | Temperature, softmax, top-k/top-p, sample | one token ID | every step |
  | Detokenize and stream | text | every step |

  Prefill and decode behave very differently. Prefill is compute-heavy and sets the **time to first token**. Decode is memory-bandwidth-bound and sets the **per-token latency** (Module 2). Also, the tokenizer is part of the model: the same text gives different IDs under a different tokenizer, so a harness must use the model's own tokenizer when it budgets context or cost.

#### 3. Assume a Llama-3-8B-like model: `d_model = 4096`, 32 layers, `vocab = 128,256`. (a) How many parameters are in the embedding matrix? (b) How many attention weights are in one block with standard multi-head attention? (c) How much memory do 8B parameters take in BF16, and why is that only a lower bound for serving?

- **My Answer:** 3a - Each embedding matrix has size [4096 x 4096]

  3b - Not sure

  3c - Not sure
- **Improvements:**
  - **3a.** The embedding matrix has one row per vocabulary token, so it is `[vocab_size, d_model] = [128,256, 4,096]`: 128,256 × 4,096 = **525,336,576 ≈ 525M** parameters. `[4096, 4096]` is the shape of an attention projection such as `W_Q` or `W_O` (`d_model × d_model`), not of the embedding. Token ID *i* simply selects row *i* (Lesson 1.3 shows the same layout with a 50,000-token example).
  - **3b.** With standard multi-head attention, each of `W_Q`, `W_K`, `W_V`, `W_O` is `[4096, 4096]` = 16,777,216 numbers. Four of them give 4 × 4096² = **67,108,864 ≈ 67.1M** per block, or about 2.15B across 32 layers. The rule of thumb to remember is **attention ≈ 4 · d_model² parameters per block** (Lesson 1.5 has the same count).
  - **3c.** Memory = parameters × bytes per parameter. BF16 takes 2 bytes, so 8B × 2 = **16 GB** for the weights alone:

    | Precision | Bytes per parameter | 8B-parameter model |
    | :--- | ---: | ---: |
    | FP32 | 4 | 32 GB |
    | BF16 / FP16 | 2 | 16 GB |
    | FP8 / INT8 | 1 | 8 GB |
    | INT4 | 0.5 | about 4 GB plus scaling overhead |

    It is only a lower bound because serving also needs the **KV cache** (it grows with every token of every concurrent request), activation workspace, framework and CUDA overhead, and headroom for memory fragmentation. 16 GB of weights do not fit on a 16 GB GPU at all, and on a 24 GB GPU they leave well under 8 GB for everything else.
- **Staff Level Improvements:** Knowing where the parameters live tells you where to optimize. Using Llama 3 8B's published configuration (32 query heads, 8 KV heads, head size 128, SwiGLU FFN with intermediate size 14,336, separate unembedding matrix):

  | Part | Calculation | Parameters | Share |
  | :--- | :--- | ---: | ---: |
  | Embedding + unembedding | 2 × 128,256 × 4,096 | 1.05B | about 13% |
  | Attention (GQA) | 32 × 41.9M | 1.34B | about 17% |
  | FFN (SwiGLU) | 32 × 3 × 4,096 × 14,336 | 5.64B | about 70% |
  | **Total** | | **about 8.03B** | |

  - The real model uses **GQA**, so `W_K` and `W_V` are `[4096, 1024]` and attention costs 41.9M per block, not the 67.1M of full multi-head attention. The FFN holds about 70% of all parameters.
  - **KV cache size** (Module 2): per token, 2 (K and V) × 8 KV heads × 128 × 2 bytes × 32 layers = 131,072 bytes = **128 KiB**. An 8k-token context is about **1 GiB per sequence**, and 32 concurrent requests need about 32 GiB, more than the weights. With full multi-head attention it would be 4 times larger, which is why GQA exists.
  - **Training** needs far more than serving: a common rule of thumb for mixed-precision training with Adam is about 16 bytes per parameter (weights, gradients, FP32 master copy, two Adam moments), so about 128 GB for 8B parameters before activations (Module 7).

#### 4. A model writes solid code but gets "how many r's are in strawberry" wrong, and it is slower and costlier on some non-English text. What is the common cause? What would you tell a team building on this model?

- **My Answer:** Not sure
- **Improvements:** The common cause is **tokenization** (Lesson 1.2). The model never sees characters. It sees token IDs, and each ID stands for a subword chunk chosen by BPE. Two consequences follow:
  - **Letter-level tasks are indirect.** "strawberry" reaches the model as a few subword chunks (the exact split depends on the tokenizer), not as ten letters. To count the r's, the model has to recall the spelling of each chunk from its training data. That is unreliable, and it is a limit of the input representation, not a lack of reasoning ability.
  - **Some languages cost more.** BPE merges are learned from the training text, which is mostly English and code. Text in other languages is split into more and smaller pieces, so the same content takes more tokens. More tokens means a higher bill (priced per token), slower output (one decode step per token), and a faster-filling context window. Each token also carries less meaning, which often hurts quality.
- **Staff Level Improvements:** This is a classic example of separating a model limit from a harness fix:
  - **For character-level work, give the model a tool** (for example code execution, `s.count("r")`) instead of hoping it spells correctly.
  - **Measure, do not guess.** Tokenize your real traffic with the model's own tokenizer and record tokens per request for each language. Budget context, latency and cost from those numbers, not from word counts. Use the wrong tokenizer and your truncation and rate-limit math will be off.
  - **Vocabulary size is a trade-off.** A larger vocabulary makes sequences shorter (fewer decode steps, cheaper attention) but makes the embedding and unembedding matrices bigger (Question 3a). Llama 3 moved from a 32k to a 128k vocabulary largely to improve this.
  - **Evaluate per language.** Quality, cost and latency can all differ between languages, so report each separately (Module 6).

#### 5. Your agent harness sometimes receives malformed JSON tool calls. List the possible causes on the model and decoding side. For each one, say what the harness can do, and which fixes guarantee valid output and which only reduce the rate.

- **My Answer:** Not sure
- **Improvements:** Treat it as a diagnosis: find which layer failed, then pick the fix that belongs to that layer (Lesson 1.7, "Why this matters for agents").

  | Cause | What it looks like | Harness response | Effect |
  | :--- | :--- | :--- | :--- |
  | Truncation | `max_tokens` is hit mid-object, so the closing `}` is missing | Check the stop reason, never parse a truncated reply, raise the limit or continue, retry | Detection is certain, but avoiding it needs enough token budget |
  | Sampling noise | A stray token lands in a structural position (high temperature, wide top-p) | Temperature 0 or low, and a tighter top-p for tool calls | Reduces the rate |
  | Format drift | Markdown fences, prose before the JSON, trailing commas, wrong field names, confusion in a long messy context | A clear schema with examples, prefill the reply with `{`, tolerant extraction, JSON Schema validation, retry with the error message, fine-tune on tool-call data (Module 7) | Reduces the rate |
  | Nothing enforces the grammar | Any token can be chosen at every step | **Constrained decoding** or a structured-output mode: illegal tokens get logit −∞ | **Guarantees** valid syntax (and schema conformance if the schema is compiled into the grammar) |

  Two things no option guarantees. First, constrained decoding can still be cut off by `max_tokens`. Second, valid JSON is not correct JSON: the model can call the wrong tool, pass a wrong argument or invent an ID.
- **Staff Level Improvements:**
  - **Separate two guarantees.** "The model always emits valid output" is only possible with constrained decoding. "An invalid call is never executed" is always possible: validate against the schema before running anything and **fail closed**. Agents should have at least the second one.
  - **Retries are not independent.** The same prompt tends to fail the same way, so feed the validation error back, cap the number of retries, and have a fallback (for example, ask the user or stop).
  - **Failures compound over a run.** At 99% validity per step, a 50-step run succeeds about 60% of the time; at 95%, about 8% (Lesson 1.7). Track the malformed-call rate as a metric, and log the raw output and the stop reason so you can tell truncation from drift from noise.
  - **Where to run it:** hosted APIs expose structured-output modes, and self-hosted engines such as vLLM support grammar-guided decoding. Constraining adds some per-step overhead, so measure it (Module 2).

#### 6. Why can training process all tokens of a sequence in parallel while generation must go one token at a time? What does that imply for inference cost, and what limits decode speed?

- **My Answer:** Training can process all sequences in parallel because the input contains multiple tokens and each token only depends on the one before it. Through causual masking we can process the matrix and generate everything that is needed. For prediction, only the last row can help generate the new token because only its output logit is used to determine the next token. The new token gets appended to the sequence and then a new token can get generated making the process sequential.
- **Improvements:** The last two sentences are the right idea for generation: each new token is an input to the next step, so the steps must run in order. Three things to fix or add:
  1. **Each token depends on all earlier tokens, not only the one before it.** The causal mask allows attention to every position up to and including the current one.
  2. **The real reason training is parallel is that the answers are already known.** In training, the full true sequence exists in advance (this is called *teacher forcing*). Every position's input is available at once, the causal mask stops position *i* from seeing the future, and each row of logits is compared with the known next token, giving `T` loss terms from one pass (Lesson 1.7). In generation, the next token does not exist until it is sampled, so step *t + 1* cannot start before step *t* finishes.
  3. **The cost and bottleneck part was not answered.** See the Staff Level Improvements below.
- **Staff Level Improvements:** Decode is **memory-bandwidth-bound**, not compute-bound. Every decode step must read all the model weights from GPU memory to produce one token for one request (Module 2 covers this in depth):

  | | Prefill | Decode |
  | :--- | :--- | :--- |
  | Tokens per pass | all `T` prompt tokens | 1 per sequence |
  | Each weight is used | for many tokens | for about one token |
  | Bottleneck | compute | memory bandwidth |
  | What users feel | time to first token | tokens per second |

  - **Rough numbers** (H100-class GPU, about 3.35 TB/s of memory bandwidth): reading 16 GB of BF16 weights takes about 4.8 ms, so one stream cannot exceed about 200 tokens per second, even before counting the KV cache reads. The compute per token is only about 16 GFLOPs, a tiny fraction of the GPU's roughly 1,000 TFLOPs, so at batch size 1 the GPU mostly waits for memory.
  - **What follows:** batching many requests shares one read of the weights across all of them (the main throughput lever); quantization shrinks the bytes to read; speculative decoding lets a large model verify several drafted tokens in one pass, using several rows of logits (Lesson 1.7); the KV cache avoids recomputing K and V for earlier tokens, which is valid only because of the causal mask (Lesson 1.6).
  - **Pricing:** this asymmetry is one reason APIs usually charge more per output token than per input token.

### Module 1 Scorecard

| Question | Topic | Result | Revisit |
| :--- | :--- | :--- | :--- |
| 1 | Attention and Q/K/V | Partial: roles, shapes and mask are right; the `Q·Kᵀ` → softmax → `·V` step is missing | Lesson 1.6 |
| 2 | One token end to end | Partial: the output path is right; RoPE is misstated, and prefill vs decode and the sampling chain are missing | Lessons 1.3, 1.5, 1.7 |
| 3 | Parameter and memory arithmetic | Gap: embedding shape, attention size and memory math | Lessons 1.3 and 1.5 |
| 4 | Tokenization in practice | Gap | Lesson 1.2 |
| 5 | Model limit vs harness fix | Gap: you already know the grammar-mask idea from Lesson 1.7 Q5; this question applies it to a harness | Lesson 1.7 |
| 6 | Training vs generation | Partial: the sequential dependency is right; the cost and bottleneck part was not covered | Module 2 |

**Carry into Module 2:** the parameter and byte arithmetic (`params × bytes`, KV cache per token), the prefill vs decode split, and why decode is limited by memory bandwidth rather than compute.

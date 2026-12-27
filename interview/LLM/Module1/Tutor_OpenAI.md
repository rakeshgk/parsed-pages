# Module 1 - LLM Fundamentals

## Lesson 1.1 - What exactly is an LLM?

An LLM is fundamentally a **next-token-prediction machine**. It does not generate an entire paragraph in a single operation; instead, it predicts the next token, appends it to the existing sequence, and repeats this process iteratively.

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
| **Memory** | Weights, activations, optimizer states | Weights, KV cache, activations |
| **Cost** | Large training compute | Repeated serving compute |

---

### Knowledge Checkpoint

#### 1. Next-token prediction: How does an LLM generate an entire paragraph, given that it predicts one token at a time?

*   **My Answer:** It looks at the entire input text provided by the user and generates the next best token. That token is appended to the input sequence, and this happens in a loop until the paragraph is generated.
*   **Improvements:** The model doesn't necessarily look at the *entire* input text; it processes the available context within its **context window**, subject to its attention architecture and masking rules. Also, it doesn't always select the absolute highest-probability token. Depending on the **decoding strategy**, it can sample from a probability distribution.
*   **Staff Level Improvements:** Explain that **autoregressive generation** is iterative: each generated token becomes part of the context for all subsequent predictions.

#### 2. Training vs. Inference: What's the fundamental difference? Why don't we normally update model weights during inference?

*   **My Answer:** Training is when the model uses enormous training data to compute model parameters. Inference is when it uses those learned parameters to make predictions on user queries. Weights are usually fixed during inference because we are predicting the next token based on previously gained knowledge.
*   **Improvements:** During training, the model performs a **forward pass** to calculate predictions and a **backward pass** to calculate gradients. An optimizer uses those gradients to update model weights. During inference, we generally only perform the forward pass. Training requires significantly more computation and memory due to gradient calculations and **optimizer states**.
*   **Staff Level Improvements:** Be able to explain the technical difference between **model weights**, **gradients**, **activations**, and **optimizer states**.

#### 3. Model vs. Harness limitation: If an LLM knows how to debug C++ but cannot execute GDB or shell commands, where is the limitation?

*   **My Answer:** The limitation is in the tool usage—specifically, the ability to collect information from the environment to help the user unblock themselves.
*   **Staff Level Improvements:** The **model** provides reasoning and knowledge. The **harness** provides capabilities and controlled access to the environment. For example, a model may know how to diagnose a segmentation fault, but without access to the process, core dump, or debugger, it cannot independently investigate the actual failure.

#### 4. Improving the model vs. harness: Give one example of improving the model and one example of improving the harness for a Linux debugging agent.

*   **My Answer:** 
    *   *Improving the model:* Teach the model more about Linux, debugging concepts, and how to interpret stack traces.
    *   *Improving the harness:* Build tools that can access the environment to run programs, collect logs, and parse those logs to extract relevant details like stack traces.
*   **Staff Level Improvements:** The harness should not blindly trust tool output. It should validate exit codes, capture `stderr`, handle timeouts, and preserve execution state. For example, a test command that times out should be handled differently from one that exits with a compilation error. This is where agent engineering starts becoming **distributed systems engineering**.

## Lesson 1.2 - Tokenization and BPE 

### What is a token?

A token is a unit of text that the model processes. A token can be:

1. An entire word.
2. Part of a word.
3. A punctuation mark.
4. A whitespace-containing text fragment.
5. A special token.

The model doesn't directly process the English words; it processes numerical token IDs.

### Why don't we use one token per word?

Imagine we create a vocabulary containing every possible English word. There are several problems:

1. New words constantly appear.
2. Programming languages contain identifiers that may never have appeared in training.
3. Different languages have different vocabularies.
4. A huge vocabulary increases the size of the model's output layer.

Instead, modern tokenizers often use **subword tokenization**. This allows the tokenizer to break unfamiliar words into smaller pieces. For example: `unbelievable` $\rightarrow$ `un` + `believ` + `able`. The exact splitting depends on the tokenizer. 

### Byte Pair Encoding (BPE)

BPE is one popular algorithm for building a subword vocabulary. The basic intuition is simple: frequently occurring sequences of characters are progressively merged into larger tokens. Initially, we could represent words as individual characters. Then BPE repeatedly:

1. Counts adjacent symbol pairs.
2. Finds the most frequent pair.
3. Merges that pair into a new symbol.
4. Repeats until the vocabulary reaches the desired size.

For example:
```text
l + o -> lo
lo + w -> low

Eventually, low becomes a single token
```

### Knowledge Checkpoint

1. Why do modern LLMs use subword tokenization instead of having one token for every possible word?

   * **My Answer:** Using a token per word has several downsides: new words can come in at any time, the model output layer can become large, and if the model is specific to helping build computer programs, the programming languages can contain constructs that might not appear in training data.
   * **Improvements:** Along with the three identified problems, we can also state this: subword tokenization allows the model to represent previously unseen words using combinations of known tokens.

2. Suppose you encounter a completely new programming identifier: `calculateCustomerSubscriptionRenewal`. How could a subword tokenizer represent this identifier even if it has never seen the complete identifier before?

   * **My Answer:** It breaks the gigantic word into subword tokens that it knows about and has already identified. These are tokens that it learned during the training phase.
   * **Improvements:** The tokenizer doesn't need to have seen the complete identifier before. It uses its existing vocabulary and learned tokenization rules to break it down.

3. If two documents contain exactly 1,000 words each, will they necessarily consume the same number of tokens? Why?

   * **My Answer:** No, the tokenizer does not consume a token per word. The actual token consumption depends on the document content, the language used, and the tokenizer strategy during training.

## Lesson 1.3 - Embeddings and Positional Encoding 

### Why do we need embeddings?

A tokenizer converts text into token IDs, but a neural network cannot inherently understand the semantic meaning of these numbers. To solve this, we convert token IDs into **embeddings**: dense numerical vectors representing tokens in a **learned vector space**. These vectors are learned during training, allowing the model to capture relationships between tokens based on their context.

For example:
```text
"I love programming"

Token IDs (Illustrative values)
[40, 982, 5821]

Token       Embedding vector (Illustrative values)
I           [0.2, 0.5, 0.1, 0.8]
love         [0.7, 0.3, 0.9, 0.2]
programming [0.4, 0.8, 0.2, 0.6]
```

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

The words are the same, but their positions—and therefore their meanings—differ. Because token embeddings alone do not convey order, Transformers require positional information.

The conceptual representation is: `Input Embedding = Token Embedding + Position Embedding`.

Common approaches include:

1. Sinusoidal positional encoding.
2. Learned positional embeddings.
3. Rotary Position Embeddings (RoPE).

### Knowledge Checkpoint

1. Why can't we directly feed token IDs such as [40, 982, 5821] into a Transformer and expect it to understand the meaning of the words?

   * **My Answer:** Those token IDs don't mean anything to the model. The model has a learned vector space that it got through training by looking at the input text. Translating the token IDs into embeddings allows the model to recognize what it learnt during training and use this to generate the next token in the sequence.
   * **Improvements:** Token ID identifies a row in the embedding matrix. The model retrieves the corresponding vector. That vector becomes an input to the Transformer layers. The Transformer processes it in context with other token representations. Embeddings are learned representations, not complete definitions of words. 

2. Suppose our vocabulary has 50,000 tokens and our embedding dimension is 4,096. How many parameters are in the embedding matrix?

   * **My Answer:** 50000 * 4096 parameters

3. Why do Transformers need positional information? What would go wrong if the model knew which words existed in a sentence but didn't know their positions?

   * **My Answer:** In most languages the position of a word in a sentence can alter the overall meaning. So it is important for the model to know not only what the word means aka token embedding but also its overall position aka positional embedding so the model gets the full context
   * **Improvements:** Without positional information, a Transformer would have no explicit representation of the order in which tokens appeared. Positional information is not necessarily added as a separate vector in every modern architecture. Some architectures, such as those using RoPE, incorporate positional information through transformations of attention queries and keys.

## Lesson 1.4 - Transformer Architecture 

### What is a Transformer?

A Transformer is a neural network architecture designed to understand relationships between elements in a sequence—such as words in a sentence, tokens in source code, or events in a log—and use those relationships to produce useful representations or predictions. It is the architecture behind most modern large language models (LLMs), including GPT, Llama, and many others.

### Why do we need a Transformer?

Imagine you give a model this sentence: `The engineer fixed the server because it was broken.`. To understand the sentence, the model needs to determine what `it` refers to. It needs to understand that:

1. "Engineer" is the person performing the action.
2. "Fixed" describes the action.
3. "Server" is the object being fixed.
4. "It" refers to the server.

In other words, understanding a word requires understanding its relationship with other words in the sequence. This is the central problem Transformers address: how can a model determine which other parts of an input are relevant to understanding each element?

### How did models approach this before Transformers?

Before Transformers became dominant, two popular approaches were Recurrent Neural Networks (RNNs) and Long Short-Term Memory networks (LSTMs). They processed sequences [one element](https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/) at a time. For example: `The (1) → engineer (2) → fixed (3) → the (4) → server (5)`. Key Limitations with this approach are

1. Difficult to parallelize sequence processing during training.
2. Information from earlier tokens can become harder to retain over long sequences.
3. Long-range relationships can be difficult to learn.

Transformers introduced a different approach. Instead of processing tokens strictly one at a time, a Transformer can process all input tokens in parallel during training and use self-attention to learn relationships between them. This is the key innovation.

### What exactly happens inside a Transformer?

At a high level, a Transformer consists of several layers stacked on top of one another. A typical Transformer layer contains two major computational components:

1. **Self-attention:** Determines how much each token should use information from other tokens.
2. **Feed-forward network (FFN):** Further processes the information for each token.

It also uses residual connections and normalization to make deep networks train effectively.

### Why is it called a Transformer?

The name comes from its ability to transform input representations into increasingly useful, context-aware representations. For example, consider the word "Java":

1. In "I write Java applications," it refers to a programming language.
2. In "I visited Java last year," it refers to an island.

The initial token representation is not enough to distinguish these meanings. As it passes through Transformer layers, attention incorporates surrounding context and creates a representation that reflects the intended meaning.

### Three Major Transformer Architectures 

#### Encoder-only (BERT)

#### Decoder-only (GPT, Llama)

#### Encoder-Decoder (T5)

### Knowledge Checkpoint 

1. What problem does a Transformer solve that makes it different from an RNN or LSTM?

   * **My Answer:** RNNs or LSTMs process tokens one at a time in a sequence. This makes it difficult to parallelize the task, it also make it difficult to learn relationships between words in a large input text or to retain learned information over long sequences
   * **Improvements:** RNNs can learn relationships across long sequences, but information can become difficult to preserve as the sequence grows. LSTMs were specifically designed to mitigate this problem.

2. Why would a Transformer need self-attention to understand the sentence "The engineer fixed the server because it was broken"?

   * **My Answer:** It needs to understand the different words and their actions in the sentence before understanding what the words it ultimately refers to. To a human that might occur naturally but to a machine / algorithm that is not the case
   * **Improvements:** Attention doesn't explicitly perform grammatical reasoning or resolve pronouns using hard-coded rules. It learns statistical relationships that help produce context-aware representations.

3. What is the main difference between a decoder-only Transformer such as GPT and an encoder-only Transformer such as BERT?

   * **My Answer:** Different attention mechanism and the architectures solve different use cases.
   * **Improvements:** You're right that they use different attention mechanisms and serve different purposes. However, let's make the distinction more precise. Encoder-only (BERT): Uses bidirectional attention. A token can attend to tokens both before and after it. Decoder-only (GPT): Uses causal attention. A token can attend only to previous tokens and itself, enabling next-token generation.

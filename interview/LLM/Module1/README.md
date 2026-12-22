# Module 1 - LLM Fundamentals

## What exactly is an LLM?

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

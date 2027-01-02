# Module 1: Additional Reading Materials

## Fundamental

1. **Jay Alammar, "The Illustrated GPT-2"**
   * The Illustrated Transformer covers the original encoder-decoder design, but your notes and nearly every current LLM are decoder-only. This one shows masked self-attention and generation step by step. It takes about 30 minutes.
2. **"Transformer Inference Arithmetic" (kipply) and "Transformer Math 101" (EleutherAI)**
   * These cover exactly what you were unsure about in Q3 and Q6: params × bytes, KV cache size and the memory-bandwidth ceiling. They're also the best bridge into Module 2.        3. **Karpathy, "Let's build the GPT Tokenizer"**
   * This explains the strawberry and non-English-cost question (Q4) betterthan the Hugging Face chapters. Pair it with a 10-minute exercise: paste English, code and another language into a token viewer such as tiktokenizer and compare token counts.
4. **Karpathy, "Let's build GPT: from scratch" (about 2 hours)**
   * If you can afford one long item, make it this one. It builds attention, the causal mask, residuals and LayerNorm in a small amount of code, and it maps directly onto Lessons 1.5 and 1.6. If you can't, watch the first hour.

## If time allows

1. **3Blue1Brown's deep learning chapters on GPT and attention.** They have the best visuals for Q/K/V.
2. **"LLM Visualization" (bbycroft.net/llm) or Transformer Explainer.** Both are interactive and show the shapes moving through the model.
3. **Holtzman et al., "The Curious Case of Neural Text Degeneration" (the top-p paper).** Read it with Hugging Face's "How to generate text" post. Both back up Lesson 1.7.
4. **The Llama 3 paper's architecture table.** It has the real numbers behind your Q3 arithmetic.
5. **Papers to skim, not study** (about 15 minutes each): "Attention Is All You Need", RoFormer (RoPE) and the GQA paper.

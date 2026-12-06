# Deep Dive: How LLM "Thinking" Tokens Work Under the Hood

This guide summarizes the mechanics, system architecture, training origins, and mental models behind reasoning LLMs (such as DeepSeek-R1, OpenAI o-series, Anthropic Claude with extended thinking, and Google Gemini with thinking).

---

## 1. The Core Loop: One Continuous Autoregressive Stream
* **Your Question / Intuition:** *When an LLM is in a "thinking" state, is it still streaming tokens? Why is it called thinking, and is something sent back externally to make it aware of its reasoning before generating the final response?*
* **How It Actually Works:**
  * **No external loop or second API call:** Nothing is sent back to the model from an external system mid-turn. At the GPU level, the neural network generates **one continuous sequence of tokens** separated by special delimiter tags (`<think>` and `</think>`, or `<thought>` and `</thought>`).
  * **How the model "knows" its own thoughts:** Because LLMs are **autoregressive**, every newly predicted token is immediately appended to the active context window (the **KV cache**) for the very next forward pass. As the model generates its internal monologue, it literally reads its own preceding tokens to condition the probabilities of the final response that follows `</think>`.
  * **Why it is called "thinking":** During Reinforcement Learning (RL), the model is rewarded for spending extra "test-time compute" inside a scratchpad—testing hypotheses, catching logic bugs, and backtracking—before committing to a final answer.
  * **Developer caveats (Billing & Context):**
    * **Billing:** Even when collapsed or hidden in a UI, thinking tokens are computed by the GPU and billed as output tokens.
    * **Multi-turn context:** Standard APIs typically strip `<think>...</think>` blocks from previous turns before sending conversation history back on the next turn so the context window does not fill up prematurely.

---

## 2. How the Inference Engine Intercepts the Stream
* **Your Question:** *How does the API or inference engine intercept the raw stream?*
* **How It Actually Works:**
  * Serving engines (such as `vLLM`, `SGLang`, or `llama.cpp`) wrap the raw GPU token generator in a lightweight **state-machine parser**.
  * Because `<think>` and `</think>` are registered as dedicated integer token IDs in the tokenizer vocabulary, the parser detects exact ID transitions without buffering partial strings, drops the delimiter tags, and changes the outgoing JSON field over Server-Sent Events (SSE).

```python
def intercept_token_stream(raw_token_generator):
  in_thinking_block = False

  for token in raw_token_generator:
    # 1. Detect delimiter transitions and swallow the tags
    if token == "<think>":
      in_thinking_block = True
      continue
    elif token == "</think>":
      in_thinking_block = False
      continue

    # 2. Route tokens into separate JSON fields
    if in_thinking_block:
      yield {"choices": [{"delta": {"reasoning_content": token}}]}
    else:
      yield {"choices": [{"delta": {"content": token}}]}
```

* **Network Payload (SSE Chunks):**
  ```json
  // Thinking phase -> UI routes to collapsible "Thinking..." box
  data: {"choices": [{"delta": {"reasoning_content": "Let's check edge cases..."}}]}

  // Final response phase -> UI routes to main chat message
  data: {"choices": [{"delta": {"content": "Here is the solution:"}}]}
  ```

---

## 3. Inference Engine vs. Harness & Vendor Differences
* **Your Question:** *Is the inference engine part of the harness, and are the interfaces the same across all LLM vendors?*
* **Two Distinct Layers of the AI Stack:**
  ```text
  [ Application / Harness ]  --> Manages prompts, tools, memory, and retry loops
             │
        ( HTTP API )
             │
  [   Inference Engine    ]  --> Runs GPU math, KV cache, and <think> tag parsing
  ```
  * **Inference Engine (Serving Runtime):** Low-level software (`vLLM`, `SGLang`, `TensorRT-LLM`, `llama.cpp`) that loads weights onto GPUs, manages the KV cache, executes forward passes, and parses `<think>` tags into HTTP chunks.
  * **Harness (Orchestration Wrapper):** Higher-level application or evaluation framework (`LangGraph`, `Claude Code`, `lm-evaluation-harness`) that assembles prompts, executes local tools (file reads, shell commands), feeds tool outputs back into subsequent turns, and handles retries.
  * **Where local tools blur the line:** Tools like `Ollama` bundle both layers into one package (a C++ inference engine beneath a lightweight CLI and HTTP server harness).

* **How Vendor Streaming & State Rules Differ:**

| Interface / Engine | Stream Reasoning Format | Multi-Turn State Rule |
| :--- | :--- | :--- |
| **vLLM / SGLang / DeepSeek** | `delta.reasoning` or `delta.reasoning_content` | Usually stripped from history on later turns |
| **OpenAI Responses API** | Dedicated `reasoning` output items + summaries | Encrypted reasoning items passed back in context |
| **Anthropic Messages API** | Content blocks (`type: "thinking"`, `thinking_delta`) | Unmodified block + `signature` required for tools |
| **Google Gemini API** | Parts flagged `thought: true` | Encrypted `thoughtSignature` required for tools |

* **Why signatures exist:** When a model pauses mid-thought to call a tool, Anthropic and Google return an encrypted signature alongside the thought block. Your harness must pass that block and signature back on the next turn so the model can verify and resume its chain of thought without exposing raw proprietary reasoning traces.
* **Why adapters exist:** Harnesses use normalization libraries (`LiteLLM`, `Vercel AI SDK`, `OpenRouter`) to translate these different schemas into one unified interface.

---

## 4. Who Tells the LLM to Use `<think>` Tags?
* **Your Question:** *Who instructs the LLM to send thinking tokens inside the thinking tags?*
* **Learned in Post-Training + Triggered by Chat Templates:**
  1. **Baked into Model Weights (Post-Training):**
     * **Tokenizer Modification:** `<think>` and `</think>` are added as special control token IDs.
     * **Supervised Fine-Tuning (SFT):** Trains the model on structured `<think>...</think>` followed by final answer examples.
     * **Reinforcement Learning (RL):** Rewards accurate final answers achieved after using the reasoning block.
     * *Why system prompts fall short:* Asking a non-reasoning model via a system prompt to "use `<think>` tags" is unreliable because it lacks these RL-hardwired control tokens.
  2. **Triggered at Runtime by the Chat Template (Jinja):**
     * **Thinking ON:** Before feeding your prompt to the GPU, the inference engine's chat template automatically prefills the opening tag at the end of the prompt:
       ```text
       <|user|>Why is the sky blue?<|assistant|><think>\n
       ```
     * **Toggling Thinking OFF:** When you pass `enable_thinking: false` or `reasoning_effort: "none"`, the chat template prefills an empty block (`<think>\n\n</think>\n`), causing the model to skip directly to the final answer.

---

## 5. Why "Scratchpad" and "Autoregressive"?
* **Your Question:** *Why use the word "scratchpad" for `<think>...</think>`, and does "autoregressive" mean the model is forced to start answering inside those tags?*
* **Key Mental Models:**
  * **"Scratchpad" = Externalized Working Memory:**
    * An LLM has a fixed number of neural network layers per forward pass—it has no internal RAM or `while` loops to hold temporary variables across steps.
    * Writing intermediate calculations, failed hypotheses, and sanity checks into `<think>...</think>` uses the context window as disposable scrap paper that the model can read back on subsequent passes.
  * **"Autoregressive" = Append-Only Execution:**
    * *"Auto"* (self) + *"regressive"* (predicting from prior values) means the model predicts one token, appends it to the end of the prompt, and feeds the updated sequence back into itself strictly left-to-right.
    * Because the model has no cursor to move backward or overwrite existing tokens, ending the formatted input with `<|assistant|><think>\n` mathematically locks the next forward pass into generating reasoning tokens inside that block first.

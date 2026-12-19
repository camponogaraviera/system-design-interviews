<div align='center'>
  <h1> Design the Frontend, Backend, and In-Browser LLM Inference Pipeline of a Web Chat Application </h1>
</div>

# About

The Mermaid diagrams below correspond to the first version of [Chat Horizon](https://chathorizon.app/). The architecture has since evolved to incorporate multiple runtime engines.

---

<!-- #region -->
<details>
  <summary><h2 id="">Frontend</h2></summary>
    
<p align="center">
  <img src="./mermaid_diagram_frontend.png" width="100%" />
</p>

</details>
<!-- #endregion -->
    
---


<!-- #region -->
<details>
  <summary><h2 id="">Backend</h2></summary>
  
<p align="center">
  <img src="./mermaid_diagram_backend.png" width="100%" />
</p>

</details>
<!-- #endregion -->

---

<!-- #region -->
<details>
  <summary><h2 id="">In-Browser LLM Inference</h2></summary>

<p align="center">
  <img src="./mermaid_diagram_ai_pipeline.png" width="60%" />
</p>

## Web Workers

From the prompt to the reply, the page stays responsive because the model runs in a Web Worker. 

  
  ```
  Main Thread (CPU Core 1)             Worker Thread (CPU Core 2)
  ------------------------             --------------------------
  UI rendering
  User input                 <--->     generateText(prompt)
  Network requests                     Model inference
  ```
  
  ```bash
  Main Thread (sends message)
      │
      │ postMessage({
      │   id: 42,
      │   prompt: "Hello"
      │ })
      V
  ──────────────────────────────
        Web Worker
  ──────────────────────────────
      receives message
             │
             V
  generateText(prompt)
             │
  waits for the model
             │
             V
  respond(42, {
      ok: true,
      result: "Hi there!"
  })
             │
             V
  Main Thread receives
  {
      id: 42,
      ok: true,
      result: "Hi there!"
  }
  ```
  
  Web Workers are a built-in browser feature.
  
  ```JavaScript
  /*
  The following example uses multithreading by executing inference in a Web Worker,
  and it uses asynchronous programming through async/await and postMessage() to handle communication between threads
  and model inference without blocking the worker's event loop.
  */
  
  self.onmessage = async (event) => {
      const result = await generateText(prompt);
      respond(id, { ok: true, result });
  };
  
  // self.onmessage -> The fact that self refers to a Web Worker means this code is running on a separate thread from the browser's main thread.
  // async/await (JS ES8) -> Syntactic sugars for asynchronous programming. It allows the function to pause while waiting for a Promise to be resolved instead of blocking the event loop.
  // postMessage() -> Makes asynchronous communication possible between threads.
  ```

</details>
<!-- #endregion -->

  ---

<!-- #region -->
<details>
  <summary><h2 id="">Quantization</h2></summary>
  
<p align="center">
  <img src="./mermaid_diagram_quantization.webp" width="60%" />
</p>

```
DEFAULT: prebuilt model               OPTIONAL: custom conversion

Download the quantized ONNX model     Download the PyTorch model from Hugging Face
from Hugging Face                           |
(q4f16/q4 for GPU, q8 for CPU)              V
      |                               Export to ONNX (fp32) 
      |                               using optimum.onnxruntime.ORTModelForCausalLM (export=True)
      |                                     |
      |                                     V
      |                               Quantize to 8-bit
      |                               using onnxruntime.quantization.quantize_dynamic()
      |                                     | 
      |                                     V
      |                               Save the model in client/public/ai-models/<id>/onnx/
      |                                 decoder_model_merged_quantized.onnx
      |                                     |
      +------------------+------------------+
                         |
                         V
      Web Worker: Transformers.js loads the tokenizer and ONNX model
      (from Browser Cache Storage, or downloads and caches them)
                         |
                         V
      onnxruntime-web creates the inference session
                         |
                         V
      WebGPU (prebuilt q4f16/q4) or WebAssembly (q8) runs the ONNX model in-browser
                         |
                         V
      Transformers.js decodes the tokens, streamed to the page
```

</details>
<!-- #endregion -->

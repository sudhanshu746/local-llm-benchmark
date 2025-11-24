   # ⚡ Local LLM Directory & Benchmark Report (2025)

**A curated guide to the state-of-the-art Large Language Models you can run locally, backed by NVIDIA DGX, RTX 50-Series, and Apple Silicon benchmarks.**

---

## 📖 Introduction
Running LLMs locally offers privacy, zero latency, and freedom from subscription fees. This repository catalogs the best open-weight models available in 2025, categorized by hardware requirements, and validated against the **NVIDIA DGX Spark & RTX Blackwell** benchmark suite.

## 🏆 The "Best Buy" Hardware Verdict
Based on strictly analyzed decode speeds (Tokens Per Second):

* **👑 Performance King:** **NVIDIA GeForce RTX 5090** (Unmatched raw speed).
* **💰 Best Value:** **NVIDIA GeForce RTX 5080** (~76% of the 5090's performance at a significantly lower projected price point).
* **🍎 Efficiency Pick:** **Mac Studio (M1 Max)** (Great for VRAM capacity, but significantly slower than dedicated NVIDIA GPUs).

---

## 📂 The Model Directory
<img width="2816" height="1536" alt="Gemini_Generated_Image_l2zgmpl2zgmpl2zg" src="https://github.com/user-attachments/assets/709a0b05-a883-4307-830c-e3d7d9b1f3e7" />

### 🟢 Lightweight Class (Laptop Friendly)
*Best for: 8GB - 16GB RAM Laptops (MacBook Air, Standard RTX Laptops)*

| Model | Parameters | Context | Description |
| :--- | :--- | :--- | :--- |
| **Llama 3.1** | **8B** | 128k | The industry standard for general instruction following. Fast, reliable, and runs on almost anything. |
| **Gemma 3** | **12B** | 8k+ | Google's open model. punched above its weight in coding and creative writing in our benchmarks. |

**🚀 Benchmark Performance (Decode Speed - Llama 3.1 8B q4_K_M):**
* **RTX 5090:** 200.00 TPS
* **RTX 5080:** 134.69 TPS
* **Jetson Thor:** 84.84 TPS
* **Mac Studio (M1 Max):** 42.31 TPS
* **Mac Mini (M4 Pro):** 33.99 TPS

---

### 🟡 Mid-Range Class (The Sweet Spot)
*Best for: 24GB VRAM (RTX 3090/4090/5090) or 32GB+ Unified Memory (Mac)*

| Model | Parameters | Description |
| :--- | :--- | :--- |
| **DeepSeek-R1** | **14B** | A "Reasoning" model specialized in complex logic and chain-of-thought processing. |
| **GPT-OSS** | **20B** | High-performance open-source model (referenced in benchmarks) excelling in batch processing. |
| **Gemma 3** | **27B** | The heavier Google model. Significantly smarter than the 12B, but requires a high-end GPU for real-time chat. |
| **Qwen 3** | **32B** | Alibaba's powerhouse. Often outperforms Llama in math and coding benchmarks. |

**🚀 Benchmark Performance (Decode Speed - DeepSeek-R1 14B q4_K_M):**
* **RTX 5090:** 113.86 TPS
* **RTX 5080:** 75.54 TPS
* **Mac Studio (M1 Max):** 23.22 TPS
* **Mac Mini (M4 Pro):** 17.82 TPS

---

### 🔴 Heavyweight Class (Workstation Only)
*Best for: Dual GPU Setups, Mac Studio Ultra (64GB+), or Enterprise hardware*

| Model | Parameters | Description |
| :--- | :--- | :--- |
| **Llama 3.1** | **70B** | The "GPT-4 class" local model. Requires massive VRAM. Unbeatable for nuance and complex tasks. |
| **GPT-OSS** | **120B** | Enterprise-grade scale. Only runnable on multi-GPU setups (like DGX Spark) or massive unified memory. |

**🚀 Benchmark Performance (Decode Speed - Llama 3.1 70B q4_K_M):**
* **RTX Pro 6000:** 32.12 TPS (Usable)
* **DGX Spark:** 4.58 TPS (Too slow for chat, good for background tasks)
* *Note: Consumer cards (RTX 5090) struggle to fit this without heavy quantization.*

---

## 📊 Comprehensive Benchmark Data
*Source: NVIDIA DGX Spark Benchmarks.xlsx - LLM.csv*

### 1. Consumer vs. Enterprise Speed Test (Llama 3.1 8B)
*Measurement: Decode Tokens Per Second (TPS). Higher is better.*

| Device | Engine | Quantization | Speed (TPS) |
| :--- | :--- | :--- | :--- |
| **GeForce RTX 5090** | Ollama | q4_K_M | **200.00** |
| **RTX Pro 6000** | Ollama | q4_K_M | **201.62** |
| **GeForce RTX 5080** | Ollama | q4_K_M | **134.69** |
| **NVIDIA Jetson Thor**| Ollama | q4_K_M | **84.84** |
| **NVIDIA DGX Spark** | Ollama | q4_K_M | **43.18** |
| **Mac Studio M1 Max** | Ollama | q4_K_M | **42.31** |
| **Mac Mini M4 Pro** | Ollama | q4_K_M | **33.99** |

### 2. The "Reasoning" Test (DeepSeek-R1 14B)
*How fast can these devices "think"?*

| Device | Speed (TPS) | Experience |
| :--- | :--- | :--- |
| **RTX 5090** | 113.86 | Instantaneous |
| **RTX 5080** | 75.54 | Very Fast |
| **Mac Studio M1**| 23.22 | Conversational |
| **Mac Mini M4** | 17.82 | Readable |

---

## 🛠️ Software Stack
To achieve these results, the following engines were used in the benchmark:

1.  **Ollama:**
    * *Best for:* Beginners and Mac users.
    * *Command:* `ollama run llama3.1`
    * *Pros:* Zero setup, huge model library.

2.  **SGLang:**
    * *Best for:* NVIDIA GPU owners wanting maximum throughput.
    * *Performance Note:* In our data, SGLang often provided higher throughput on the **RTX Pro 6000** for batch processing compared to Ollama.

---

## 📝 Definitions
* **TPS (Tokens Per Second):** The speed at which the AI types. Human reading speed is ~5-10 TPS. Anything above 20 TPS feels "real-time."
* **Prefill:** How fast the AI reads your prompt.
* **Decode:** How fast the AI writes the answer.
* **Quantization (q4, q8):** Compressing the model. `q4` is standard; `q8` is higher quality but slower and larger.

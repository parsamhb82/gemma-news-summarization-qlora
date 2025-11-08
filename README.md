# Gemma News Summarization with QLoRA

This project fine-tunes the **Gemma-2B-Instruct** model for **news summarization** using **QLoRA**, allowing training on limited GPU hardware. The goal was to explore lightweight parameter-efficient fine-tuning (PEFT) while keeping compute costs low.

---

## ✨ Key Features
- Uses **QLoRA** to train only lightweight LoRA adapter layers
- Trained on a **3090 GPU** with limited VRAM resources
- Fine-tuned for **3 epochs** with:
  - Learning rate: `2e-5`
  - Batch size: `1`
- Only LoRA parameters were updated — original model weights remain frozen

---

## 📊 Training Results

| Metric | Value |
|-------|-------|
| Training loss (start → end) | 2.22 → 2.03 |
| Validation loss | Slight increase by final epoch (mild overfitting) |
| ROUGE-1 | ~0.27 |
| ROUGE-2 | ~0.10 |
| ROUGE-L | ~0.21 |

The model captures **main ideas** but sometimes produces **simplified or less detailed summaries**. This is expected given the small model size and resource-efficient setup.

---

## 📝 Example Behavior
The model generally produces coherent summaries that reflect the main theme of news articles, though sometimes lacking fine-grained detail compared to human-written highlights.

---

## 🛠️ Tools & Libraries
- `transformers`
- `peft` (QLoRA)
- `datasets`
- `bitsandbytes`
- `accelerate`
- `torch`

---

## 🎯 Takeaways
- QLoRA enables fine-tuning of large models on limited hardware.
- Small models can summarize reasonably well but struggle with nuance.
- There is a trade-off between **model size**, **training time**, and **summary quality**.

---

## 📜 License
MIT License (you may replace with your preferred one)

---

## 🤝 Contributions
Pull requests and improvements are welcome!


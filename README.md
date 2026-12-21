# Hi, I'm spider-llxxyy 👋

Final-year **Artificial Intelligence** undergraduate. I build practical AI systems
end-to-end: data → training → evaluation → interactive demo.

My current focus is **MedAssist**, an open-source medical multimodal assistant
built as three connected projects — from image recognition to a fine-tuned
medical LLM to a multimodal consultation chatbot.

> ⚠️ **Disclaimer**: All medical-related outputs in these projects are for
> academic demonstration only. They are **not medical advice** and must not be
> used for diagnosis or treatment decisions.

## 🏗️ MedAssist — project pipeline

| Stage | Repository | What it does | Status |
|-------|-----------|--------------|--------|
| 1. Vision | `medvision` | Skin-lesion classification on public ISIC data with rigorous evaluation (AUC / F1 / calibration / ablations) | 🚧 In progress |
| 2. Language | `medllm-tune` | QLoRA fine-tuning of Qwen2.5-7B-Instruct for Chinese medical QA, with before/after benchmark comparison | 📅 Planned |
| 3. Multimodal | `medchat-vl` | Qwen2.5-VL fine-tuned on medical VQA; integrates the Stage-1 classifier as a tool in a Gradio consultation demo | 📅 Planned |

Each repository ships with an English README, reproducible training/evaluation
scripts, quantitative results, and a runnable demo.

## 🧰 Tech stack

Python · PyTorch · Hugging Face Transformers / PEFT · Gradio · Weights & Biases

## 📫 Contact

- GitHub: you are here — feel free to open an issue on any project.

---

*Built with limited compute (RTX 4060 Laptop + rented cloud GPUs) and a lot of
curiosity. Stars and feedback welcome!*

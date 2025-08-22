# llama-sbic

In many complex annotation tasks, teams rely on human labellers, which can introduce bias and consume substantial time and effort. This project explores a practical alternative by fine-tuning large language models on domain-specific data to act as annotators. I focused on implied bias classification, an important problem in natural language understanding, and compare fine-tuned LLMs against standard baselines.

## Dataset

I used the Social Bias Inference Corpus (SBIC), a large collection of 150,000+ annotated social media posts that span biases toward multiple demographic groups. SBIC captures both subtle and explicit forms of bias, making it a strong base for training and evaluation.

<p align="center">
    <img src="auxil/data.png">
</p>

## Methodology

I applied instruction tuning to adapt the LLaMA-2 (7B) model for three targets: hasBiasedImplications (binary classification), offensiveYN (multi-class classification), and targetMinority (text generation). To keep compute and memory costs low, I used Parameter-Efficient Fine-Tuning (PEFT) with QLoRA. Each target is treated as a separate single-task problem with its own instruction dataset. Every instance contains an instruction that defines the task, an optional input for context, and the expected output. The model is fine-tuned in a supervised manner to produce the correct output from the instruction and input.

Experiments were run on Google Colab with T4 GPUs. The base model and tokenizer were loaded from Hugging Face Transformers and quantized to 4-bit for QLoRA, reducing the number of trainable parameters to roughly one percent of the original model size

<p align="center">
    <img src="auxil/instructions.png">
    <img src="auxil/format.png">
</p>

The fine-tuned models consistently outperform baselines across all evaluated targets, though they do not reach state-of-the-art results. The findings underscore persistent challenges in bias detection, issues of generalisation, and the importance of diverse, high-quality annotations. Ethical considerations are central, including the risk of reinforcing existing biases and the broader societal implications of automated bias detection.

This work is inspired from Darshan Rajopadhye. 
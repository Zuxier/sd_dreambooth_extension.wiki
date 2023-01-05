# Training Methods

## Dreambooth
Dreambooth presents a new approach for "personalizing" text-to-image synthesis models, allowing them to generate novel photorealistic images of specific subjects in different contexts while preserving their key identifying features. The approach involves fine-tuning a pre-trained, diffusion-based text-to-image framework using low-resolution versions of the subject's images and text prompts containing a unique identifier followed by the class name of the subject. A class-specific prior preservation loss is also introduced to prevent overfitting and encourage the generation of diverse instances of the same class.
## Finetuning
## Lora
LoRA, in particular, fine-tunes the "residual" of a model instead of the entire model by decomposing it into low-rank matrices and only fine-tuning certain parameters, such as the attention layers of a transformer model. This results in a much smaller model.
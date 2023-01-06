Here is a list of all the setting that one can edit in the extension

**Amount of time to pause between Epochs (in seconds)**<BR>
When 'Pause After N Epochs' is greater than 0, this is the amount of time, in seconds, that training will be paused for <BR>
<BR>
**API Key:**<BR>
Used for securing the Web API. Click the refresh button to the right to (re)generate your key, the trash icon to remove it.<BR>
<BR>
**Apply Horizontal Flip:**<BR>
Randomly decide to flip images horizontally.<BR>
<BR>
**Batch Size**<BR>
How many images to process at once per training step<BR>
<BR>
**Cache Latents**<BR>
When this box is checked latents will be cached. Caching latents will use more VRAM, but improve training speed.<BR>
<BR>
**Center Crop**<BR>
If an image is too larg. crop it from the center.<BR>
<BR>
**Class Batch Size**<BR>
How many classifier/regularization images to generate at once.<BR>
<BR>
**Class Prompt**<BR>
A prompt for generating classification/regularization images. See the readme for more info.<BR>
<BR>
**Class Token**<BR>
When using [filewords]. this is the class identifier to use/find in existing prompts. Should be a single word.<BR>
<BR>
**Classification CFG Scale**<BR>
The Classifier-Free Guidance Scale to use for classifier/regularization images.<BR>
<BR>
**Classification Dataset Directory**<BR>
The directory containing classification/regularization images.<BR>
<BR>
**Classification Image Negative Prompt**<BR>
A negative prompt to use when generating class images. Can be empty.<BR>
<BR>
**Classification Steps**<BR>
The number of steps to use when generating classifier/regularization images.<BR>
<BR>
**Clip Skip**<BR>
Use output of nth layer from back of text encoder (n>=1.<BR>
<BR>
**Concepts List**<BR>
The path to the concepts JSON file. or a JSON string.<BR>
<BR>
**Constant/Linear Starting Factor**<BR>
Sets the initial learning rate to the main_lr * this value. If you had a target LR of .000006 and set this to .. the scheduler would start at .000003 and increase until it reached .000006.<BR>
<BR>
**Custom Model Name**<BR>
A custom name to use when saving .ckpt and .pt files. Subdirectories will also be named this.<BR>
<BR>
**Dataset Directory**<BR>
The directory containing training images.<BR>
<BR>
**Existing Prompt Contents**<BR>
If using [filewords. this tells the string builder how the existing prompts are formatted.<BR>
<BR>
**Extract EMA Weights**<BR>
If EMA weights are saved in a mode. these will be extracted instead of the full Unet. Probably not necessary for training or fine-tuning.<BR>
<BR>
**Generate A .ckpt file when saving during training.**<BR>
When enable. a checkpoint will be generated at the specified epoch intervals while training is active. This also controls manual generation using the 'save weights' button while training is active.<BR>
<BR>
**Generate A .ckpt file when training completes.**<BR>
When enable. a checkpoint will be generated when training completes successfully.<BR>
<BR>
**Generate A .ckpt file when training is cancelled.**<BR>
When enable. a checkpoint will be generated when training is cancelled by the user.<BR>
<BR>
**Generate Ckpt**<BR>
Generate a checkpoint at the current training level.<BR>
<BR>
Generate Class Images<BR>
Create classification images using training settings without training.<BR>
<BR>
Generate Classification Images Using txt2img<BR>
Use the source checkpoint and TXT2IMG to generate class images. Generate Graph<BR>
Generate graphs from training logs showing learning rate and loss averages over the course of training. Generate lora weights when saving during training.<BR>
When enable. lora .pt files will be generated at each specified epoch interval during training. This also affects whether .pt files will be generated when manually clicking the 'Save Weights' button. Generate lora weights when training completes.<BR>
When enable. lora .pt files will be generated when training completes. Generate lora weights when training is cancelled.<BR>
When enable. lora .pt files will be generated when training is cancelled by the user. Generate Sample Images<BR>
Generate sample images using the currently saved diffusers model. Generate Samples<BR>
Trigger sample generation after the next training epoch. Gradient Accumulation Steps<BR>
Number of updates steps to accumulate before performing a backward/update pass. You should try to make this the same as your batch size. Gradient Checkpointing<BR>
This is a technique to reduce memory usage by clearing activations of certain layers and recomputing them during a backward pass. Effectivel. this trades extra computation time for reduced memory usage. Graph Smoothing Steps<BR>
How many timesteps to smooth graph data over. A lower value means a more jagged graph with more informatio. higher value will make things prettier but slightly less accurate. Half Model<BR>
Enable this to generate model with fp16 precision. Results in a smaller checkpoint with minimal loss in quality. HuggingFace Token<BR>
Your huggingface token to use for cloning files. Import Model from Huggingface Hub<BR>
Import a model from Huggingface.co instead of using a local checkpoint. Hub model MUST contain diffusion weights. Instance Prompt<BR>
A prompt describing the subject. Use [Filewords] to parse image filename/.txt to insert existing prompt here. Instance Token<BR>
When using [filewords. this is the instance identifier that is unique to your subject. Should be a single word. Learning Rate Scheduler<BR>
The learning rate scheduler to use. All schedulers use the provided warmup time except for 'constant'. Learning Rate Warmup Steps<BR>
Number of steps for the warmup in the lr scheduler. LR will start at 0 and increase to this value over the specified number of steps. Learning Rate<BR>
The rate at which the model learns. Default is 2e-6. Load Settings<BR>
Load last saved training parameters for the model. Log Memory<BR>
Log the current GPU memory usage. Lora Model<BR>
The Lora model to load for continued fine-tuning or checkpoint generation. Lora UNET Learning Rate<BR>
The learning rate at which to train lora unet. Regular learning rate is ignored. Lora Text Learning Rate<BR>
The learning rate at which to train lora text encoder. Regular learning rate is ignored. Lora Text Weight<BR>
What percentage of the lora weights should be applied to the text encoder when creating a checkpoint. Lora Weight<BR>
What percentage of the lora weights should be applied to the unet when creating a checkpoint. Max Token Length<BR>
Maximum token length to respect. You probably want to leave this at 75. Memory Attention<BR>
The type of memory attention to use. 'Xformers' will provide better performance than flash_attentio. but requires a separate installation. Min Learning Rate<BR>
The minimum learning rate to decrease to over time. Mixed Precision<BR>
Use FP16 or BF16 (if available) will help improve memory performance. Required when using 'xformers'. Model Path<BR>
The URL to the model on huggingface. Should be in the format of 'developer/model_name'. Model<BR>
The model to train. Name<BR>
The name of the model to create. Number of Hard Resets<BR>
Number of hard resets of the lr in cosine_with_restarts scheduler. Number of Samples to Generate<BR>
How many samples to generate per subject. Pad Tokens<BR>
Pad the input images token length to this amount. You probably want to do this. Pause After N Epochs<BR>
Number of epochs after which training will be paused for the specified time. Useful if you want to give your GPU a rest. Performance Wizard (WIP)<BR>
Attempt to automatically set training parameters based on total VRAM. Still under development. Polynomial Power<BR>
Power factor of the polynomial scheduler. Pretrained VAE Name or Path<BR>
To use an alternate VA. you can specify the path to a directory containing a pytorch_model.bin representing your VAE. Preview Prompts<BR>
Generate a JSON representation of prompt data used for training. Prior Loss Weight<BR>
Prior loss weight. Resolution<BR>
The resolution of input images. You probably want to pre-process them to match this. Sample CFG Scale<BR>
The Classifier-Free Guidance Scale to use for preview images. Sample Image Prompt<BR>
The prompt to use when generating preview images. Sample Prompt<BR>
The prompt to use to generate a sample imag. Sample Prompt Template File<BR>
The path to a txt file to use for sample prompts. Use [filewords] or [name] to insert class token in sample prompt. Sample Negative Prompt<BR>
A negative prompt to use when generating preview images. Sample Seed<BR>
The seed to use when generating samples. Set to -1 to use a random seed every time. Sample Steps<BR>
The number of steps to use when generating classifier/regularization images. Sanity Sample Prompt<BR>
A prompt used to generate a 'baseline' image that will be created with other samples to verify model fidelity. Sanity Sample Seed<BR>
The seed to use when generating the validation sample image. -1 is not supported. Scale Position<BR>
The percent in training where the 'final' learning rate should be achieved. If training at 100 epochs and this is set to 0.2. the final LR will be reached at epoch 25. Save Checkpoint to Subdirectory<BR>
When enable. checkpoints will be saved to a subdirectory in the selected checkpoints folder. Save Settings<BR>
Save the current training parameters to the model config file. Save separate diffusers snapshots when saving during training.<BR>
When enable. a unique snapshot of the diffusion weights will be saved at each specified epoch interval. This uses more HDD space (A LOT. but allows resuming from trainin. including the optimizer state. Save separate diffusers snapshots when training completes.<BR>
When enable. a unique snapshot of the diffusion weights will be saved when training completes. This uses more HDD spac. but allows resuming from training including the optimizer state. Save separate diffusers snapshots when training is cancelled.<BR>
When enable. a unique snapshot of the diffusion weights will be saved when training is canceled. This uses more HDD spac. but allows resuming from training including the optimizer state. Save Model Frequency (Epochs)<BR>
Save a checkpoint every N epochs. Save Preview(s) Frequency (Epochs)<BR>
Generate preview images every N epochs. Save Model Frequency (Step)<BR>
Save a checkpoint every N epochs. Must be divisible by batch number. Save Preview(s) Frequency (Step)<BR>
Generate preview images every N steps. Must be divisible by batch number. Save Weights<BR>
Save weights/checkpoint/snapshot as specified in the saving section for saving 'during' training. Scheduler<BR>
Model scheduler to use. Only applies to models before 2.0. Set Gradients to None When Zeroing<BR>
When performing the backwards pas. gradients will be set to non. instead of creating a new empty tensor. This will slightly improve VRAM. Shuffle Tags<BR>
When enable. tags after the first .' in a prompt will be randomly ordere. which can potentially improve training. Shuffle After Epoch<BR>
When enable. will shuffle the dataset after the first epoch. Will enable text encoder training and latent caching (More VRAM). Source Checkpoint<BR>
The source checkpoint to extract for training. Text Encoder Epochs<BR>
The number of steps per image (Epoch) to train the text encoder for. Set to -1 to train the same amount as the Une. set to 0 to not train at all. Total Number of Class/Reg Images<BR>
Total number of classification/regularization images to use. If no images exis. they will be generated. Set to 0 to disable prior preservation. Train Text Encoder<BR>
Enabling this will provide better results and editabilit. but cost more VRAM. Train<BR>
Start training. Train Imagic Only<BR>
Uses Imagic for training instead of full dreamboot. useful for training with a single instance image. Training Steps Per Image (Epochs)<BR>
This is the total number of training steps that will be performed on each instance image. Training Wizard (Object/Style)<BR>
Calculate training parameters for a non-human subject based on number of instance images and set larning rate. Disables prior preservation. Training Wizard (Person)<BR>
Calculate training parameters for a human subject based on number of instance images and set learning rate. Enables prior preservation. Use 8bit Adam<BR>
Enable this to save VRAM.
<BR>
Use CPU Only (SLOW)<BR>
Guess what - this will be incredibly slo. but it will work for < 8GB GPUs.<BR>
<BR>
Use Concepts List<BR>
Train multiple concepts from a JSON file or string.<BR>
<BR>
Use Epoch Values for Save Frequency<BR>
When enable. save frequencies below are based on number of epochs. When disable. frequencies are based on number of training steps. Use Lifetime Epochs When Saving<BR>
When checke. will save preview images and checkpoints using lifetime epoch. versus current training epochs. Use Lifetime Steps When Saving<BR>
When checke. will save preview images and checkpoints using lifetime step. versus current training steps. Use EMA<BR>
Enabling this will provide better results and editabilit. but cost more VRAM. Use LORA<BR>
Uses Low-rank Adaptation for Fast Text-to-Image Diffusion Fine-tuning. Uses less VRA. saves a .pt file instead of a full checkpointGenerate Classification 
<BR>
Images Using txt2img<BR>
Use the source checkpoint and TXT2IMG to generate class images.<BR>
<BR>
Generate Graph<BR>
Generate graphs from training logs showing learning rate and loss averages over the course of training.<BR>
<BR>
Generate lora weights when saving during training.<BR>
When enable. lora .pt files will be generated at each specified epoch interval during training. This also affects whether .pt files will be generated when manually clicking the 'Save Weights' button.<BR>
<BR>
Generate lora weights when training completes.<BR>
When enable. lora .pt files will be generated when training completes.<BR>
<BR>
Generate lora weights when training is cancelled.<BR>
When enable. lora .pt files will be generated when training is cancelled by the user.<BR>
<BR>
Generate Sample Images<BR>
Generate sample images using the currently saved diffusers model.<BR>
<BR>
Generate Samples<BR>
Trigger sample generation after the next training epoch.<BR>
<BR>
Gradient Accumulation Steps<BR>
Number of updates steps to accumulate before performing a backward/update pass. You should try to make this the same as your batch size.<BR>
<BR>
Gradient Checkpointing<BR>
This is a technique to reduce memory usage by clearing activations of certain layers and recomputing them during a backward pass. Effectivel. this trades extra computation time for reduced memory usage.<BR>
<BR>
Graph Smoothing Steps<BR>
How many timesteps to smooth graph data over. A lower value means a more jagged graph with more informatio. higher value will make things prettier but slightly less accurate.<BR>
<BR>
Half Model<BR>
Enable this to generate model with fp16 precision. Results in a smaller checkpoint with minimal loss in quality.<BR>
<BR>
HuggingFace Token<BR>
Your huggingface token to use for cloning files.<BR>
<BR>
Import Model from Huggingface Hub<BR>
Import a model from Huggingface.co instead of using a local checkpoint. Hub model MUST contain diffusion weights.<BR>
<BR>
Instance Prompt<BR>
A prompt describing the subject. Use [Filewords] to parse image filename/.txt to insert existing prompt here.<BR>
<BR>
Instance Token<BR>
When using [filewords. this is the instance identifier that is unique to your subject. Should be a single word.<BR>
<BR>
Learning Rate Scheduler<BR>
The learning rate scheduler to use. All schedulers use the provided warmup time except for 'constant'.<BR>
<BR>
Learning Rate Warmup Steps<BR>
Number of steps for the warmup in the lr scheduler. LR will start at 0 and increase to this value over the specified number of steps.<BR>
<BR>
Learning Rate<BR>
The rate at which the model learns. Default is 2e-6.<BR>
<BR>
Load Settings<BR>
Load last saved training parameters for the model.<BR>
<BR>
Log Memory<BR>
Log the current GPU memory usage.<BR>
<BR>
Lora Model<BR>
The Lora model to load for continued fine-tuning or checkpoint generation.<BR>
<BR>
Lora UNET Learning Rate<BR>
The learning rate at which to train lora unet. Regular learning rate is ignored.<BR>
<BR>
Lora Text Learning Rate<BR>
The learning rate at which to train lora text encoder. Regular learning rate is ignored.<BR>
<BR>
Lora Text Weight<BR>
What percentage of the lora weights should be applied to the text encoder when creating a checkpoint.<BR>
<BR>
Lora Weight<BR>
What percentage of the lora weights should be applied to the unet when creating a checkpoint.<BR>
<BR>
Max Token Length<BR>
Maximum token length to respect. You probably want to leave this at 75.<BR>
<BR>
Memory Attention<BR>
The type of memory attention to use. 'Xformers' will provide better performance than flash_attentio. but requires a separate installation.<BR>
<BR>
Min Learning Rate<BR>
The minimum learning rate to decrease to over time.<BR>
<BR>
Mixed Precision<BR>
Use FP16 or BF16 (if available) will help improve memory performance. Required when using 'xformers'.<BR>
<BR>
Model Path<BR>
The URL to the model on huggingface. Should be in the format of 'developer/model_name'.<BR>
<BR>
Model<BR>
The model to train.<BR>
<BR>
Name<BR>
The name of the model to create.<BR>
<BR>
Number of Hard Resets<BR>
Number of hard resets of the lr in cosine_with_restarts scheduler.<BR>
<BR>
Number of Samples to Generate<BR>
How many samples to generate per subject.<BR>
<BR>
Pad Tokens<BR>
Pad the input images token length to this amount. You probably want to do this.<BR>
<BR>
Pause After N Epochs<BR>
Number of epochs after which training will be paused for the specified time. Useful if you want to give your GPU a rest.<BR>
<BR>
Performance Wizard (WIP)<BR>
Attempt to automatically set training parameters based on total VRAM. Still under development.<BR>
<BR>
Polynomial Power<BR>
Power factor of the polynomial scheduler.<BR>
<BR>
Pretrained VAE Name or Path<BR>
To use an alternate VA. you can specify the path to a directory containing a pytorch_model.bin representing your VAE.<BR>
<BR>
Preview Prompts<BR>
Generate a JSON representation of prompt data used for training.<BR>
<BR>
Prior Loss Weight<BR>
Prior loss weight.<BR>
<BR>
Resolution<BR>
The resolution of input images. You probably want to pre-process them to match this.<BR>
<BR>
Sample CFG Scale<BR>
The Classifier-Free Guidance Scale to use for preview images.<BR>
<BR>
Sample Image Prompt<BR>
The prompt to use when generating preview images.<BR>
<BR>
Sample Prompt<BR>
The prompt to use to generate a sample imag.<BR>
<BR>
Sample Prompt Template File<BR>
The path to a txt file to use for sample prompts. Use [filewords] or [name] to insert class token in sample prompt.<BR>
<BR>
Sample Negative Prompt<BR>
A negative prompt to use when generating preview images.<BR>
<BR>
Sample Seed<BR>
The seed to use when generating samples. Set to -1 to use a random seed every time.<BR>
<BR>
Sample Steps<BR>
The number of steps to use when generating classifier/regularization images.<BR>
<BR>
Sanity Sample Prompt<BR>
A prompt used to generate a 'baseline' image that will be created with other samples to verify model fidelity.<BR>
<BR>
Sanity Sample Seed<BR>
The seed to use when generating the validation sample image. -1 is not supported.<BR>
<BR>
Scale Position<BR>
The percent in training where the 'final' learning rate should be achieved. If training at 100 epochs and this is set to 0.2. the final LR will be reached at epoch 25.<BR>
<BR>
Save Checkpoint to Subdirectory<BR>
When enable. checkpoints will be saved to a subdirectory in the selected checkpoints folder.<BR>
<BR>
Save Settings<BR>
Save the current training parameters to the model config file.<BR>
<BR>
Save separate diffusers snapshots when saving during training.<BR>
When enable. a unique snapshot of the diffusion weights will be saved at each specified epoch interval. This uses more HDD space (A LOT. but allows resuming from trainin. including the optimizer state.<BR>
<BR>
Save separate diffusers snapshots when training completes.<BR>
When enable. a unique snapshot of the diffusion weights will be saved when training completes. This uses more HDD spac. but allows resuming from training including the optimizer state.<BR>
<BR>
Save separate diffusers snapshots when training is cancelled.<BR>
When enable. a unique snapshot of the diffusion weights will be saved when training is canceled. This uses more HDD spac. but allows resuming from training including the optimizer state.<BR>
<BR>
Save Model Frequency (Epochs)<BR>
Save a checkpoint every N epochs.<BR>
<BR>
Save Preview(s) Frequency (Epochs)<BR>
Generate preview images every N epochs.<BR>
<BR>
Save Model Frequency (Step)<BR>
Save a checkpoint every N epochs. Must be divisible by batch number.<BR>
<BR>
Save Preview(s) Frequency (Step)<BR>
Generate preview images every N steps. Must be divisible by batch number.<BR>
<BR>
Save Weights<BR>
Save weights/checkpoint/snapshot as specified in the saving section for saving 'during' training.<BR>
<BR>
Scheduler<BR>
Model scheduler to use. Only applies to models before 2.0.<BR>
<BR>
Set Gradients to None When Zeroing<BR>
When performing the backwards pas. gradients will be set to non. instead of creating a new empty tensor. This will slightly improve VRAM.<BR>
<BR>
Shuffle Tags<BR>
When enable. tags after the first .' in a prompt will be randomly ordere. which can potentially improve training.<BR>
<BR>
Shuffle After Epoch<BR>
When enable. will shuffle the dataset after the first epoch. Will enable text encoder training and latent caching (More VRAM).<BR>
<BR>
Source Checkpoint<BR>
The source checkpoint to extract for training.<BR>
<BR>
Text Encoder Epochs<BR>
The number of steps per image (Epoch) to train the text encoder for. Set to -1 to train the same amount as the Une. set to 0 to not train at all.<BR>
<BR>
Total Number of Class/Reg Images<BR>
Total number of classification/regularization images to use. If no images exis. they will be generated. Set to 0 to disable prior preservation.<BR>
<BR>
Train Text Encoder<BR>
Enabling this will provide better results and editabilit. but cost more VRAM.<BR>
<BR>
Train<BR>
Start training.<BR>
<BR>
Train Imagic Only<BR>
Uses Imagic for training instead of full dreamboot. useful for training with a single instance image.<BR>
<BR>
Training Steps Per Image (Epochs)<BR>
This is the total number of training steps that will be performed on each instance image.<BR>
<BR>
Training Wizard (Object/Style)<BR>
Calculate training parameters for a non-human subject based on number of instance images and set larning rate. Disables prior preservation.<BR>
<BR>
Training Wizard (Person)<BR>
Calculate training parameters for a human subject based on number of instance images and set learning rate. Enables prior preservation.<BR>
<BR>
Use 8bit Adam<BR>
Enable this to save VRAM.<BR>
<BR>
Use CPU Only (SLOW)<BR>
Guess what - this will be incredibly slo. but it will work for < 8GB GPUs.<BR>
<BR>
Use Concepts List<BR>
Train multiple concepts from a JSON file or string.<BR>
<BR>
Use Epoch Values for Save Frequency<BR>
When enable. save frequencies below are based on number of epochs. When disable. frequencies are based on number of training steps.<BR>
<BR>
Use Lifetime Epochs When Saving<BR>
When checke. will save preview images and checkpoints using lifetime epoch. versus current training epochs.<BR>
<BR>
Use Lifetime Steps When Saving<BR>
When checke. will save preview images and checkpoints using lifetime step. versus current training steps.<BR>
<BR>
Use EMA<BR>
Enabling this will provide better results and editabilit. but cost more VRAM.<BR>
<BR>
**Use LORA**<BR>
Uses Low-rank Adaptation for Fast Text-to-Image Diffusion Fine-tuning. Uses less VRA. saves a .pt file instead of a full checkpoint<BR>
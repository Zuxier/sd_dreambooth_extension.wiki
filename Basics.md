# Training Methods

## Dreambooth
Dreambooth is a new approach for "personalizing" text-to-image synthesis models, allowing them to generate novel photorealistic images of specific subjects in different contexts while preserving their key identifying features.<br />
The approach involves fine-tuning a pre-trained, diffusion-based text-to-image framework using low-resolution versions of the subject's images and text prompts containing a unique identifier followed by the class name of the subject.<br />
A class-specific prior preservation loss is also introduced to prevent overfitting and encourage the generation of diverse instances of the same class.

![image](https://user-images.githubusercontent.com/120954436/210856202-f26866ff-eb1b-462f-ac98-ff8f45f9f0e0.png)

## Finetuning
Finetuning is the standard approach for big datasets, only the captions of the images are used [filewords].<br />
**Class images are not used.**<br />
This results in a model that doesn't need instance token, and reacts to any prompt.<br />

![image](https://user-images.githubusercontent.com/120954436/210855116-f999b9df-445d-48bd-8c95-758d900d271f.png)

## Hybrid
By using a Instance Token in combination to [filewords] as instance prompt. The Trained Dataset will be linked to that Instance Token.
This minimize the bleed but requires the token in every prompt (ohwx french bulldog)
![image](https://user-images.githubusercontent.com/120954436/210855764-2f8c3241-062a-4ec8-b77b-193fff432d29.png)

  
## Lora
LoRA, fine-tunes the "residual" of a model instead of the entire model by decomposing it into low-rank matrices and only fine-tuning certain parameters, such as the attention layers of a transformer model. This results in a much smaller model.

# UI
## Models Selection
![image](https://user-images.githubusercontent.com/120954436/210857806-f34b1975-3f73-45ae-b90e-1cede631e2f6.png)

## Tabs
### Create
![image](https://user-images.githubusercontent.com/120954436/210857253-d34ccaec-1169-4686-974a-4730a12dbf38.png)
### Settings
![image](https://user-images.githubusercontent.com/120954436/210860835-1b38b22b-9eea-4ab7-b795-76635fbfc1f8.png)
### Concepts
![image](https://user-images.githubusercontent.com/120954436/210870442-fedadcb1-2ea0-4b66-b777-293c69bb9320.png)
### Saving
![image](https://user-images.githubusercontent.com/120954436/210871568-738e1e0b-9b62-4e36-a121-413f023eca22.png)
### Generate
![image](https://user-images.githubusercontent.com/120954436/210871752-1d48a427-3ebd-445a-9039-3e9128edd366.png)
### Output
![image](https://user-images.githubusercontent.com/120954436/210873389-2f0a0a4f-eef3-430a-8412-a5116de34aed.png)
<BR>
The output section of the extension inform of the status of the extension.<BR>
It will show training progress during training, showing the current steps, the total steps, the lifetime steps and the trained epochs<BR>
On training completion it will show a generated sample image paired with a loss graph and a VRAM usage graph<BR>
<BR>
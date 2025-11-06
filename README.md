# ai-slop-detection

Detecting AI Slop: A Deep Learning Approach

Project Summary

With the advancement in generative models like Stable Diffusion and GPT, there is a rapid rise in AI-generated posts on social media which are so indistinguishable from real-world, human-captured content that they can easily fool most humans. An account on TikTok called @soralice posted a video that has amassed an outrageous 56.4 million views. People in the comment section are expressing feelings of rage, sympathy, and concern, not realizing that the post (and all other posts on the page) are AI-generated, which are leaving people afraid of such cults (for example, @hankgreen and @beshowtoolsai).

On one hand, we do cheer on each advancement that's happening in the world of AI as it has filled many accessibility gaps, but we must also be wary of such tactics of mass emotion manipulation. It is important to us to be able to distinguish between what's AI-generated and what's not.

Through our project, we'll try to tackle this problem in Text and Image based posts.

Approach

Given that our core problem is to predict if the social media post (image and text) was AI-generated or human-generated, we aim to investigate text and/or image modalities to better capture the characteristics of a deceptive post. Keeping this in mind, we would be focusing on developing a multimodal model with modality dropout.

Image Modality: We intend to test architectures like ResNet and Vision Transformer to get embedding.

Text Modality: We are considering RoBERTa using CLS token representation or pooled embeddings.

Fusion: These modalities could be fused using methods like simple concatenation or cross-modal attentions, enabling the model to learn correlations between text and visual cues.

Datasets

GenImage Dataset: real vs. AI-generated images from multiple generators.

MAGE Dataset: human-written vs. machine-generated text across multiple domains.

Fakeddit Dataset: for joint image-text samples to test multimodal fusion.

Resources & Related Work

GenImage: A Million-Scale Benchmark for Detecting AI-Generated Image

https://arxiv.org/abs/2306.08571

CIFAKE: Image Classification and Explainable Identification of AI-Generated Synthetic Images

https://arxiv.org/abs/2303.14126

MAGE: Machine-generated Text Detection in the Wild

https://arxiv.org/abs/2305.13242

r/Fakeddit: A New Multimodal Benchmark Dataset for Fine-grained Fake News Detection

https://arxiv.org/abs/1911.03854

MIDAS: Multimodal Identification of Deceptive AI-generated Social posts

https://arxiv.org/html/2509.25991v1

i

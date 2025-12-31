# Nano-VLM-from-scratch
Build a Nano Vision-Language Model (VLM) from scratch! This project implements a tiny CLIP-style architecture using a custom CNN image encoder and a Transformer-based text encoder. Includes a synthetic dataset of 243 shape-color-position pairs, contrastive loss training, and bidirectional image-text retrieval. 


NanoVLM: Building a CLIP-style VLM from ScratchThis repository contains the complete implementation of a Nano Vision-Language Model (VLM). Instead of fine-tuning, this model is built and pre-trained end-to-end to understand the relationship between synthetic images of colored shapes and their natural language descriptions.

🌟 Key Features
1. Custom Synthetic Dataset: 243 unique image-caption pairs featuring 3 shapes, 9 colors, and 9 positions generated using PIL.
2. Dual-Encoder Architecture:Image Encoder: A lightweight CNN backbone.Text Encoder: A Transformer-based model utilizing Multi-Head Attention (MHA).
3. Contrastive Learning: Implementation of CLIP-style symmetric cross-entropy loss to align image and text embeddings.
4. Bidirectional Retrieval: Demonstrated success in both Image-to-Text and Text-to-Image tasks.
5.  Performance: The model achieves high semantic alignment by projecting both modalities into a shared 256-dimensional latent space.

   

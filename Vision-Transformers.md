<html>
<body>
<!--StartFragment--><html><head></head><body><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">The GitHub URL you provided (https://github.com/ananddddubey/Vision-Transformers) doesn't appear to have a public repository. The search results show similar Vision Transformers repositories from other users but not the exact one you mentioned.</p><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Since I cannot access the specific repository content, I'll write a comprehensive wiki for Vision Transformers based on the well-known information from the field:</p><hr class="bg-quiet h-px border-0"><h1 class="font-editorial font-bold first:mt-xs mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg leading-[1.5em] lg:text-xl" id="vision-transformers-vit-wiki">Vision Transformers (ViT) Wiki</h1><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="overview">Overview</h2><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Vision Transformers (ViT)</strong> are a revolutionary architecture that applies Transformer models—originally designed for natural language processing—to image recognition tasks. Introduced by Google Research in 2020, ViT demonstrates that Transformers can match or exceed state-of-the-art convolutional neural networks (CNNs) when applied directly to image patches.<span class="citation-nbsp"></span><span>[<a href="https://arxiv.org/pdf/2010.11929.pdf">arxiv</a>]</span></p><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="key-paper">Key Paper</h2><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Title</strong>: "An Image is Worth 16×16 Words: Transformers for Image Recognition at Scale"</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Authors</strong>: Alexey Dosovitskiy et al. (Google Research)</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Publication</strong>: ICLR 2021</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>arXiv</strong>: <a rel="nofollow noopener" class="reset interactable cursor-pointer decoration-1 underline-offset-1 text-super hover:underline" target="_blank" href="https://arxiv.org/abs/2010.11929"><span class="text-box-trim-both">2010.11929</span></a><span class="citation-nbsp"></span><span>[<a href="https://arxiv.org/pdf/2010.11929.pdf">arxiv</a>]</span></p></li></ul><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="core-concept">Core Concept</h2><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Unlike traditional CNNs that use image-specific inductive biases, ViT treats an image as a <strong>sequence of patches</strong> and processes it using a standard Transformer encoder:<span class="citation-nbsp"></span><span>[<a href="https://arxiv.org/pdf/2010.11929.pdf">arxiv</a>]</span></p><div class="group relative my-[1em]"><div class="sticky top-0 z-10 h-0" aria-hidden="true" style="overflow: hidden; visibility: hidden;"><div class="w-full overflow-hidden bg-raised border-x md:max-w-[90vw] border-subtlest ring-subtlest divide-subtlest"></div></div><div class="w-full overflow-auto scrollbar-subtle rounded-lg border md:max-w-[90vw] border-subtlest ring-subtlest divide-subtlest bg-raised">
Aspect | CNN | ViT
-- | -- | --
Architecture | Convolutional layers | Transformer encoder
Inductive Biases | Image-specific (locality, translation) | Minimal (only patch extraction)
Processing | Spatial convolution | Sequence of patches
Pre-training | Moderate data | Large datasets required

</div></div><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="performance">Performance</h2><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">ViT matches or exceeds state-of-the-art CNNs on image classification datasets:</p><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>ImageNet</strong>: Competitive accuracy with ResNet and EfficientNet<span class="citation-nbsp"></span><span>[<a href="https://arxiv.org/pdf/2010.11929.pdf">arxiv</a>]</span></p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Pre-training</strong>: Works surprisingly well when coupled with large-scale pre-training<span class="citation-nbsp"></span><span>[<a href="https://arxiv.org/pdf/2010.11929.pdf">arxiv</a>]</span></p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Resource Efficiency</strong>: Substantially fewer computational resources needed for training<span class="citation-nbsp"></span><span>[<a href="https://github.com/nakshatrasinghh/Vision-Transformer">github</a>]</span></p></li></ul><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="variants-and-extensions">Variants and Extensions</h2><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-base first:mt-0" id="vision-transformer-variants">Vision Transformer Variants:<span class="citation-nbsp"></span><span>[<a href="https://www.youtube.com/watch?v=j3VNqtJUoz0">youtube</a>]</span></h2><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Swin Transformer</strong>: Hierarchical architecture with shifted windows<span class="citation-nbsp"></span><span>[<a href="https://www.youtube.com/watch?v=j3VNqtJUoz0">youtube</a>]</span></p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>DeiT (Data-efficient Image Transformer)</strong>: Improved training efficiency<span class="citation-nbsp"></span><span>[<a href="https://www.youtube.com/watch?v=j3VNqtJUoz0">youtube</a>]</span></p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Video Vision Transformers (ViViT)</strong>: Extension to video data<span class="citation-nbsp"></span><span>[<a href="https://github.com/0xD4rky/Vision-Transformers">github</a>]</span></p></li></ul><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-base first:mt-0" id="other-implementations">Other Implementations:<span class="citation-nbsp"></span><span>[<a href="https://github.com/sovit-123/vision_transformers">github</a>]</span></h2><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Image classification</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Image segmentation</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Object detection</p></li></ul><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="when-to-use-vit">When to Use ViT</h2><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">✅ <strong>Best for</strong>:</p><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Large-scale pre-training available</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Need global feature understanding</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Transfer learning to multiple tasks</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Computational efficiency is important</p></li></ul><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">❌ <strong>Less suitable for</strong>:</p><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Small datasets without pre-training</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Need strong local feature extraction</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Limited computational resources for pre-training</p></li></ul><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="implementation-resources">Implementation Resources</h2><ul class="marker:text-quiet list-disc pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Official</strong>: Google Research <span class="inline-flex" aria-label="google-research/vision_transformer - GitHub" data-state="closed"><a rel="nofollow noopener" class="reset interactable cursor-pointer decoration-1 underline-offset-1 text-super hover:underline" target="_blank" href="https://github.com/google-research/vision_transformer"><span class="text-box-trim-both">vision_transformer</span></a></span><span class="citation-nbsp"></span><span>[<a href="https://github.com/google-research/vision_transformer">github</a>]</span></p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Educational</strong>: Multiple repositories with tutorials and explanations<span class="citation-nbsp"></span><span>[<a href="https://github.com/lanl/vision_transformers_explained">github</a>]</span></p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>PyPI Package</strong>: <code>vision-transformers</code> for ViT implementations<span class="citation-nbsp"></span><span>[<a href="https://pypi.org/project/vision-transformers/">pypi</a>]</span></p></li></ul><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="key-differences-from-cnns">Key Differences from CNNs</h2><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">ViT fundamentally differs from CNNs in its approach:<span class="citation-nbsp"></span><span>[<a href="https://github.com/nakshatrasinghh/Vision-Transformer">github</a>]</span><span class="citation-nbsp"></span><span>[<a href="https://www.youtube.com/watch?v=j3VNqtJUoz0">youtube</a>]</span></p><ol class="marker:text-quiet list-decimal pl-8"><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>No Convolution</strong>: Pure transformer without convolutional layers</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Global vs Local</strong>: Self-attention captures global relationships vs CNN's local convolution</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Data Dependency</strong>: Requires large datasets for optimal performance</p></li><li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;>p]:pt-0 [&amp;>p]:mb-2 [&amp;>p]:my-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Architecture Simplicity</strong>: Standard Transformer encoder with minimal modifications</p></li></ol><h2 class="font-editorial font-bold mb-2 mt-4 [.has-inline-images_&amp;]:clear-end text-lg first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="conclusion">Conclusion</h2><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top">Vision Transformers represent a paradigm shift in computer vision, demonstrating that Transformers can be directly applied to image recognition without CNN-specific architectures. When pre-trained on large datasets, ViT achieves excellent results while requiring fewer computational resources, making it a powerful alternative to convolutional networks.<span class="citation-nbsp"></span><span>[<a href="https://github.com/nakshatrasinghh/Vision-Transformer">github</a>]</span></p><hr class="bg-quiet h-px border-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:align-top"><strong>Note</strong>: If you have access to the specific repository at <code>https://github.com/ananddddubey/Vision-Transformers</code>, please share its README or documentation content so I can create a more tailored wiki for that specific implementation.</p></body></html><!--EndFragment-->
</body>
</html>The GitHub URL you provided (https://github.com/ananddddubey/Vision-Transformers) doesn't appear to have a public repository. The search results show similar Vision Transformers repositories from other users but not the exact one you mentioned.

Since I cannot access the specific repository content, I'll write a comprehensive wiki for Vision Transformers based on the well-known information from the field:

***

# Vision Transformers (ViT) Wiki

## Overview

**Vision Transformers (ViT)** are a revolutionary architecture that applies Transformer models—originally designed for natural language processing—to image recognition tasks. Introduced by Google Research in 2020, ViT demonstrates that Transformers can match or exceed state-of-the-art convolutional neural networks (CNNs) when applied directly to image patches. [[arxiv](https://arxiv.org/pdf/2010.11929.pdf)](https://arxiv.org/pdf/2010.11929.pdf)

## Key Paper

- **Title**: "An Image is Worth 16×16 Words: Transformers for Image Recognition at Scale"
- **Authors**: Alexey Dosovitskiy et al. (Google Research)
- **Publication**: ICLR 2021
- **arXiv**: [[2010.11929](https://arxiv.org/abs/2010.11929)](https://[arxiv](https://arxiv.org/pdf/2010.11929.pdf).org/abs/2010.11929) [arxiv](https://arxiv.org/pdf/2010.11929.pdf)

## Core Concept

Unlike traditional CNNs that use image-specific inductive biases, ViT treats an image as a **sequence of patches** and processes it using a standard Transformer encoder: [[arxiv](https://arxiv.org/pdf/2010.11929.pdf)](https://arxiv.org/pdf/2010.11929.pdf)

| Aspect | CNN | ViT |
|--------|-----|-----|
| Architecture | Convolutional layers | Transformer encoder |
| Inductive Biases | Image-specific (locality, translation) | Minimal (only patch extraction) |
| Processing | Spatial convolution | Sequence of patches |
| Pre-training | Moderate data | Large datasets required |

## Architecture Components

### 1. **Input Patching**
- Image is divided into fixed-size patches (typically 16×16 pixels)
- Each patch is flattened into a vector
- Patches form a sequence similar to token sequences in NLP [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)

### 2. **Patch Embedding**
- Linear projection of each patch to embedding dimension
- Creates trainable patch embeddings [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)

### 3. **CLS Token**
- Additional learnable token added to sequence
- Used for classification tasks (similar to BERT) [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)

### 4. **Positional Embeddings**
- Learnable positional embeddings added to each patch
- Provides spatial information since Transformers are position-agnostic [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)

### 5. **Transformer Encoder**
- Multiple layers of:
  - **Multi-head Self-Attention**: Captures relationships between patches globally [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)
  - **Layer Normalization**: Stabilizes training [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)
  - **Feed-Forward Network**: MLP for feature transformation [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)
- Residual connections after each component [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)

### 6. **Classification Head**
- Feed-forward network applied to CLS token output
- Produces final class predictions [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)

## Key Advantages

| Advantage | Description |
|-----------|-------------|
| **Global Attention** | Captures relationships across entire image, not just local regions  [[wikidocs](https://wikidocs.net/237408)](https://wikidocs.net/237408) |
| **Scalability** | Performance improves with larger datasets and model sizes  [[arxiv](https://arxiv.org/pdf/2010.11929.pdf)](https://arxiv.org/pdf/2010.11929.pdf) |
| **Computational Efficiency** | Requires fewer computational resources than CNNs when pre-trained  [[arxiv](https://arxiv.org/pdf/2010.11929.pdf)](https://arxiv.org/pdf/2010.11929.pdf) |
| **Transfer Learning** | Excellent performance across multiple benchmarks (ImageNet, CIFAR-100, VTAB)  [[github](https://github.com/nakshatrasinghh/Vision-Transformer)](https://github.com/nakshatrasinghh/Vision-Transformer) |

## Performance

ViT matches or exceeds state-of-the-art CNNs on image classification datasets:

- **ImageNet**: Competitive accuracy with ResNet and EfficientNet [[arxiv](https://arxiv.org/pdf/2010.11929.pdf)](https://arxiv.org/pdf/2010.11929.pdf)
- **Pre-training**: Works surprisingly well when coupled with large-scale pre-training [[arxiv](https://arxiv.org/pdf/2010.11929.pdf)](https://arxiv.org/pdf/2010.11929.pdf)
- **Resource Efficiency**: Substantially fewer computational resources needed for training [[github](https://github.com/nakshatrasinghh/Vision-Transformer)](https://github.com/nakshatrasinghh/Vision-Transformer)

## Variants and Extensions

### Vision Transformer Variants: [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)
- **Swin Transformer**: Hierarchical architecture with shifted windows [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)
- **DeiT (Data-efficient Image Transformer)**: Improved training efficiency [[youtube](https://www.youtube.com/watch?v=j3VNqtJUoz0)](https://www.youtube.com/watch?v=j3VNqtJUoz0)
- **Video Vision Transformers (ViViT)**: Extension to video data [[github](https://github.com/0xD4rky/Vision-Transformers)](https://github.com/0xD4rky/Vision-Transformers)

### Other Implementations: [[github](https://github.com/sovit-123/vision_transformers)](https://github.com/sovit-123/vision_transformers)
- Image classification
- Image segmentation
- Object detection

## When to Use ViT

✅ **Best for**:
- Large-scale pre-training available
- Need global feature understanding
- Transfer learning to multiple tasks
- Computational efficiency is important

❌ **Less suitable for**:
- Small datasets without pre-training
- Need strong local feature extraction
- Limited computational resources for pre-training

## Implementation Resources

- **Official**: Google Research [[vision_transformer](https://github.com/google-research/vision_transformer)](https://[github](https://github.com/google-research/vision_transformer).com/google-research/vision_transformer) [github](https://github.com/google-research/vision_transformer)
- **Educational**: Multiple repositories with tutorials and explanations [[github](https://github.com/lanl/vision_transformers_explained)](https://github.com/lanl/vision_transformers_explained)
- **PyPI Package**: `vision-transformers` for ViT implementations [[pypi](https://pypi.org/project/vision-transformers/)](https://pypi.org/project/vision-transformers/)

## Key Differences from CNNs

ViT fundamentally differs from CNNs in its approach: [[github](https://github.com/nakshatrasinghh/Vision-Transformer)](https://github.com/nakshatrasinghh/Vision-Transformer)

1. **No Convolution**: Pure transformer without convolutional layers
2. **Global vs Local**: Self-attention captures global relationships vs CNN's local convolution
3. **Data Dependency**: Requires large datasets for optimal performance
4. **Architecture Simplicity**: Standard Transformer encoder with minimal modifications

## Conclusion

Vision Transformers represent a paradigm shift in computer vision, demonstrating that Transformers can be directly applied to image recognition without CNN-specific architectures. When pre-trained on large datasets, ViT achieves excellent results while requiring fewer computational resources, making it a powerful alternative to convolutional networks. [[github](https://github.com/nakshatrasinghh/Vision-Transformer)](https://github.com/nakshatrasinghh/Vision-Transformer)

***

**Note**: If you have access to the specific repository at `https://github.com/ananddddubey/Vision-Transformers`, please share its README or documentation content so I can create a more tailored wiki for that specific implementation.
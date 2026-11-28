# Optimization of Deep Neural Networks for Efficient Resource Utilization

LaTeX source for Namratha Sanjay's master's thesis at Chalmers University of Technology and the University of Gothenburg.

**Thesis:** *Optimization of Deep Neural Networks for Efficient Resource Utilization*  
**Author:** Namratha Sanjay  
**Institution:** Department of Computer Science and Engineering, Chalmers University of Technology and University of Gothenburg

## Overview

This thesis investigates model compression techniques for deploying deep neural networks on resource-constrained hardware. It evaluates Post-Training Quantization (PTQ), Quantization-Aware Training (QAT), and sensitivity-guided mixed-precision quantization for image classification and semantic segmentation.

The experiments compare:

- MobileNetV2 and ResNet50 on Mini-ImageNet classification
- FCN-ResNet18 on Cityscapes semantic segmentation
- Full precision (FP32), FP16, uniform INT8 PTQ, uniform INT8 QAT, and mixed-precision configurations
- Compression ratio, accuracy or mIoU retention, latency, throughput, and speed-up
- NVIDIA TensorRT, PyTorch, and NVIDIA's PyTorch-Quantization Toolkit

Maintaining activation precision at 6 bits or higher provides a strong trade-off between compression and accuracy. The 4MP-A8 configuration achieved up to 7.84x compression on FCN-ResNet18 while reducing mIoU by less than 1%, while configurations with 4-bit activations showed substantially larger degradation.

## Repository Structure

```text
Main.tex                       Main thesis document
Main.pdf                       Compiled thesis
Readme.pdf                     Existing LaTeX template documentation
include/
  frontmatter/                 Cover, title page, abstract, and acknowledgements
  Introduction.tex             Motivation, research questions, and contributions
  Theory.tex                   Neural-network and quantization background
  Methods.tex                  Experimental methods and quantization implementation
  Results.tex                  Evaluation results and discussion
  Conclusion.tex               Conclusions and future directions
  backmatter/                  Appendices
  settings/                    LaTeX package and layout configuration
figure/                        Thesis figures and images
references.bib                 Primary bibliography
mendeley.bib                   Additional bibliography references
readme/                        Original LaTeX template documentation
```

## Building the Thesis

The document uses `minted`, so the LaTeX toolchain needs Pygments and must be run with shell escape enabled.

```bash
pdflatex -shell-escape Main.tex
bibtex Main
pdflatex -shell-escape Main.tex
pdflatex -shell-escape Main.tex
```

The bibliography command may instead be `biber` if the bibliography configuration is changed, but the current document uses `bibtex` with `IEEEtran` style.

## Key Results

- ResNet50 and MobileNetV2 were evaluated on Mini-ImageNet with FP32, FP16, PTQ, QAT, and mixed-precision configurations.
- Uniform PTQ reduced model size, but MobileNetV2 experienced an accuracy drop of 11.3%.
- Mixed-precision layer assignment used first-order gradient sensitivity analysis and Pareto-frontier optimization to select per-layer weight and activation precision.
- FCN-ResNet18 achieved 57.29% mIoU with 7.84x compression and a 0.97% accuracy drop using 4MP-A6.
- Lowering activation precision to 4 bits caused substantial degradation, especially for MobileNetV2 and FCN-ResNet18.
- TensorRT PTQ and QAT improved deployment latency and throughput on the NVIDIA Tesla T4 used for experiments.

## Notes

All experiments were conducted on a cloud-based NVIDIA Tesla T4 GPU. The thesis discusses the resulting edge-deployment considerations, limitations of Tesla T4-based evaluation, and the need for future testing across representative mobile and embedded platforms.

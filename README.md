# Yury Volokitin

**Engineering Leader | Computer Vision | Applied AI | Independent Researcher**

Based in the Netherlands 🇳🇱

I lead engineering teams and build software at the intersection of computer vision, machine learning and distributed systems.

Previously at Intel, I led an engineering team working on Intel Geti, a computer vision platform for developing and deploying AI models.

My current work focuses on high-resolution computer vision, efficient inference, on-device AI and developer tools for machine learning.

---

## Current Projects

### [Volokitin Vision](https://github.com/yvolokitin/volokitin-vision)

An open-source Python toolkit for high-resolution computer vision, object detection, fine-tuning and evaluation.

The project explores how to preserve fine visual details in large images while reducing computational costs.

- High-resolution image processing for 4K and 8K imagery
- Object detection with RF-DETR
- Tiled inference and adaptive region selection
- Custom dataset fine-tuning
- Multi-class detection and evaluation
- Cross-platform inference on NVIDIA CUDA, Apple Silicon and CPU
- Experimental neural network architectures for small-object detection

[Source Code](https://github.com/yvolokitin/volokitin-vision) · [Benchmarks](https://github.com/yvolokitin/volokitin-vision/tree/main/benchmarks) · [Research Roadmap](https://github.com/yvolokitin/volokitin-vision/blob/main/docs/hires-research.md)

### [Vision Radar](https://radar.annotateit.ai/)

Research, analysis and weekly publications covering computer vision, foundation models, physical AI, robotics and emerging AI technologies.

### [Computer Vision Datasets](https://github.com/yvolokitin/demo-datasets)

A collection of practical datasets and examples for object detection, instance segmentation, classification, keypoint detection and industrial visual inspection.

---

## Independent Research

### Crop Placement and Weak-Box Filtering in Tiled 4K Car Detection

*Research in progress · Manuscript in preparation*

How much computational work can we eliminate while preserving detection quality on high-resolution images?

My current research investigates spatial information, crop placement and confidence filtering around frozen object detectors.

Selected experimental results using RF-DETR Small on 175 Songdo 4K frames containing 6,212 car annotations.

| Hardware | Full Grid | Six-Crop Pipeline | Speedup | Δ Recall |
|---|---:|---:|---:|---:|
| Apple M4 Max | 170.27 ms | 81.93 ms | **2.08×** | −0.77 pp |
| NVIDIA RTX 3090 | 104.30 ms | 69.23 ms | **1.51×** | −0.85 pp |

The results compare a six-crop pipeline with spatial support against a strict 15-crop baseline. Performance varies across scenes, and independent validation remains an important next step.

[Experimental Protocols](https://github.com/yvolokitin/volokitin-vision/tree/main/experiments) · [NVIDIA Results](https://github.com/yvolokitin/volokitin-vision/tree/main/experiments/rtx) · [Research Reproducibility](https://github.com/yvolokitin/volokitin-vision/tree/main/papers/paper01)

---

## Research Interests

- High-resolution computer vision
- Small-object detection
- Adaptive computation and sparse inference
- Efficient neural network architectures
- Vision Transformers and Vision-Language Models
- Edge AI and on-device inference
- Model optimization and deployment
- Data-centric AI
- Industrial visual inspection

---

## Technology Stack

| Area | Technologies |
|---|---|
| **AI & Machine Learning** | PyTorch, OpenVINO, ONNX Runtime, OpenCV |
| **Computer Vision** | RF-DETR, SAM, Vision Transformers, CLIP, SigLIP |
| **Inference & Acceleration** | CUDA, Apple MPS, WebGPU, Core ML |
| **Languages** | Python, C++, Java, Scala, Go, TypeScript, Dart |
| **Applications** | React, Flutter, Tauri, Spring Boot |
| **Infrastructure** | Kubernetes, Docker, AWS, GitHub Actions |
| **Architecture** | Distributed Systems, Microservices, Cloud-Native Applications |

---

## Engineering Leadership

My engineering background spans AI platforms, enterprise software, embedded systems and cross-platform applications.

I have experience building and scaling engineering teams, leading technical strategy and delivering complex software products from early prototypes to production.

Areas of professional focus include:

- AI and machine learning engineering
- Engineering management and organizational growth
- Software architecture and platform engineering
- Research-to-production workflows
- Developer experience and engineering productivity
- Open-source development

---

## Connect

I'm interested in collaborating on computer vision research, efficient AI architectures, open-source projects and practical applications of machine learning.

[LinkedIn](https://www.linkedin.com/in/yuravolokitin/) · [GitHub](https://github.com/yvolokitin) · [Vision Radar](https://radar.annotateit.ai/)

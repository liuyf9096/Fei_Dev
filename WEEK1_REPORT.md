# Week 1 Work Log

**Company:** FEI TECH LLC  
**Project:** Vision-Based Face Mask Detection System  
**Week:** Feb 23 – Feb 27, 2026  
**Total Hours:** 22 Hours  

---

## Monday (Feb 23) – Project Planning & YOLOv8 Study (4h)

- Defined project objective: develop a computer vision system for detecting face mask usage.
- Researched object detection frameworks.
- Studied YOLOv8 architecture:
  - Backbone (CSPDarknet)
  - Neck (PAN-FPN)
  - Detection head
- Reviewed source code.
- Ran official example inference scripts.

**Outcome:** Established technical direction using YOLOv8.

---

## Tuesday (Feb 24) – YOLOv8 Experiment (5h)

- Collected small dataset.
- Configured training environment.
- Trained YOLOv8 model.
- Evaluated detection performance.
- Uploaded experiment code to GitHub.

**Outcome:** Successful detection of masked and unmasked individuals.

---

## Wednesday (Feb 25) – CNN Baseline Model (4h)

- Designed lightweight CNN model.
- Implemented image classification architecture.
- Compared:
  - YOLOv8 (object detection)
  - CNN (classification)

**Goal:** Evaluate performance vs resource usage.

---

## Thursday (Feb 26) – Testing & Optimization (4h)

- Measured:
  - Accuracy
  - Inference time
  - Resource consumption
- Tested CNN model on static images.

**Result:** CNN works for single image classification.

---

## Friday (Feb 27) – Model Comparison & Analysis (5h)

- Benchmarked YOLOv8 vs CNN:
  - Precision
  - Recall
  - Speed
  - Deployment complexity
- Documented comparison results.

**Conclusion:**  
YOLOv8 suitable for real-time detection.  
CNN suitable for lightweight deployment.

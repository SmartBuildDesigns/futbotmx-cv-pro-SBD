# Copa FutBotMX - Computer Vision Challenge (Professional Category)

## Inspiration: Where the Idea Comes From

This project was born from the core vision of the Copa FutBotMX: merging the global passion for soccer with advanced technological innovation. Recognizing the robotic soccer field as more than just a video feed, our team approached the challenge by treating the pitch as a dynamic spatial matrix. 

The inspiration stems from the intersection of artificial intelligence and spatial geometry. We realized that by applying advanced mapping concepts—similar to those used in complex architectural and engineering environments—we could transform raw pixel data into structured, tactical narratives. The goal was not only to track objects but to understand the spatial relationships and kinematics between the robotic agents, the ball, and the field itself over time.

## Objective and Development Approach

Our primary objective is to design and implement a highly robust, reproducible computer vision pipeline that extends the out-of-the-box capabilities of Meta's Segment Anything Model 3 (SAM 3). We aim to provide deep tactical insights into robotic soccer matches through a hybrid architecture of deep learning and spatial logic.

The development is structured across four main technical pillars:

* **Domain-Specific Segmentation (SAM 3 Fine-Tuning):** We utilize SAM 3 as our foundational engine for object detection. To meet the high-performance standards of the Professional Category, we fine-tune the model using domain-specific data from the tournament. This ensures highly accurate segmentation of the pitch, allied robots, rival robots, and the ball, mitigating issues caused by dynamic lighting and AI camera perspectives.
* **Spatial Tracking and Mapping (SLAM & OpenCV):** We couple the segmentation outputs with Simultaneous Localization and Mapping (SLAM) techniques and OpenCV algorithms. This integration allows us to build a stable geometric representation of the field, maintain continuous trajectory tracking, resolve temporary occlusions, and calculate the precise kinematics of each robot.
* **Algorithmic Event Detection:** Using the extracted spatial coordinates, we apply generative algorithms and spatial logic to analyze interactions over time. This enables the automated and accurate detection of key match events, such as passes, interceptions, shots on goal, and collisions.
* **Tactical Data Visualization:** The final stage of our pipeline translates complex spatial-temporal metrics into high-impact visual analytics. We generate dynamic heatmaps to evaluate zone activity and render Voronoi diagrams to illustrate space control and possession in real-time, providing a comprehensive technical narrative of the match's tactical evolution.

## References & Resources

* **SAM 3 Official Repository:** [facebookresearch/sam3](https://github.com/facebookresearch/sam3)
* **SAM 3 Model Weights (Hugging Face):** [facebook/sam3](https://huggingface.co/facebook/sam3)
* **SAM 3 Research Paper:** Carion et al. (2025). "SAM 3: Segment Anything with Concepts." [arXiv:2511.16719](https://arxiv.org/abs/2511.16719)
* **Dataset & Tournament Info:** [Copa FutBotMX Official Site](https://secihti.mx/futbotmx/)

---
*Developed for the Copa FutBotMX 2026.*

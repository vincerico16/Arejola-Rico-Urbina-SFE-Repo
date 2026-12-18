## Lab 03: Deep Learning and Computer Vision (December 13, 2026)

Idea: Develop a camera-based physique analysis system using computer vision and a pretrained model to analyze selected muscle groups from front and side body images. The system will identify apparent muscular imbalances or less-developed areas and provide suggested exercises based on the analysis.

Problem it addresses: Most fitness applications provide general workout recommendations without considering an individual's visible physique. Gym goers without access to a fitness trainer may have difficulty identifying which muscle groups need more attention.

Closest existing work:

1. Muscle Vision (Moran et al., 2022) – Uses real-time pose estimation and machine learning to recognize exercises through webcam input. It demonstrates the use of body keypoints for fitness-related analysis but focuses on exercise classification rather than physique assessment.

2. Android-Based Indoor Physical Activities Detection and Monitoring System (Khan et al., 2023) – Uses a smartphone camera and pose estimation to detect physical activities. It demonstrates the potential of camera based fitness monitoring but does not evaluate visible muscle development.

3. Real-Time Fitness Exercise Classification and Counting from Video Frames (Riccio, 2024) – Uses body landmarks and joint angles to classify exercises and count repetitions. However, its focus is movement recognition rather than visual physique assessment.

Data needed: Standardized front and side body images from consenting adult volunteers, along with fitness expert assessments of selected visible muscle groups. Images should follow consistent camera angles, distance, lighting, and posture. A small pilot dataset can be collected first to evaluate feasibility before expanding data collection. Participant images must be handled securely, with informed consent and appropriate privacy safeguards.

Compute Requirements: A laptop or PC for development and testing, Google Colab GPU for optional model training or fine-tuning, and a smartphone camera for image capture and real-time demonstration. A pretrained pose estimation model may be used without training from scratch.

Biggest risk: Obtaining reliable expert assessments and enough diverse participant images. Differences in lighting, clothing, camera distance, body posture, and image quality may affect the system's results. Another challenge is distinguishing actual muscular development from visual differences caused by body fat, posture, and camera perspective.

Team interest (1-5): 3
Feasibility (1-5): 3
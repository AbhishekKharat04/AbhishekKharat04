# Abhishek Kharat

I’m a final-year B.E. student in Automation and Robotics at Modern Education Society’s Wadia College of Engineering, Pune. My focus is applied machine learning. I’m particularly interested in how to evaluate a model’s decisions and how to run it when computing power is limited.

## Selected projects

### [Industrial defect inspection](https://github.com/AbhishekKharat04/defect-rag)
Given a photo of a manufactured part, which reference images help explain a possible defect? This project uses CLIP to encode the photo and Qdrant to retrieve visually similar examples for a vision-language model. The [pipeline test](https://github.com/AbhishekKharat04/defect-rag/blob/main/tests/test_pipeline.py) shows how an image moves from encoding through retrieval, with a mock generator for the final answer.

### [Disaster response environment](https://github.com/AbhishekKharat04/disaster_response_env)
An OpenEnv simulation for evaluating how an agent allocates limited resources during a fire, earthquake, or hurricane. The [grading code](https://github.com/AbhishekKharat04/disaster_response_env/blob/master/server/grader.py) checks whether the agent sends resources where they are needed and adjusts its decisions as conditions change.

### [ShipSage](https://github.com/AbhishekKharat04/repo-sage)
A deployment-planning tool built for the IBM Bob Hackathon. It inspects a GitHub repository for signals such as tests, Docker configuration, and CI workflows, then generates starter files for review. The [repository analyzer](https://github.com/AbhishekKharat04/repo-sage/blob/master/analyzer.py) shows how it selects files and identifies the project’s stack.

## Final-year project

My team is developing a mobile robot that inspects objects before picking and placing them. A Raspberry Pi 4B is our compute target. The question I want to test is how reliably a lightweight detector can identify an object, and how long each prediction takes on the Pi’s CPU.

[LinkedIn](https://www.linkedin.com/in/abhishek-robotics/) · [Email](mailto:abhikharat0424@gmail.com)

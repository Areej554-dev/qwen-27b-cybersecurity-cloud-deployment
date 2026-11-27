
# Qwen 27B Cybersecurity AI - Cloud Deployment

## Project Overview

This project demonstrates the deployment of a 27B parameter cybersecurity-focused AI language model in a cloud environment using Google Colab.

The model was deployed using llama.cpp and an NVIDIA Tesla T4 GPU with CUDA acceleration.

## Technologies Used

- Google Colab
- NVIDIA Tesla T4 GPU
- llama.cpp
- CUDA
- GGUF model format
- IQ4_XS quantization

## Model Information

- Model: Qwen3.8-27B-Uncensored-Cyber-Agentic
- Format: GGUF
- Quantization: IQ4_XS
- Model size: Approximately 15 GB

## Deployment Process

1. Configured the Google Colab runtime.
2. Verified GPU availability using NVIDIA-SMI.
3. Installed CUDA-enabled llama.cpp.
4. Downloaded the quantized GGUF model.
5. Configured GPU offloading and context parameters.
6. Successfully loaded and executed the model.

## Cybersecurity Testing

The deployed model was tested using:

- Brute-force attack explanation and defensive measures.
- Vulnerability, threat, and risk analysis.
- Sample login-log analysis for suspicious authentication activity.

## Troubleshooting

During deployment, several challenges were encountered and resolved:

- Long compilation and installation times.
- GPU memory limitations.
- Context-size errors.
- Stale GPU processes.
- Temporary cloud runtime storage and reset issues.

## Project Report

The complete project report, including deployment screenshots, technical configuration, troubleshooting, and results, is available in this repository.

## Learning Outcomes

This project provided practical experience in cloud computing, GPU-based AI deployment, model quantization, CUDA acceleration, cybersecurity analysis, and technical troubleshooting.

## Acknowledgement

Special thanks to my instructor, NASTALIQUE TARIQ, for assigning this practical project and encouraging hands-on learning.

## Disclaimer

This project was conducted for educational and cybersecurity research purposes in a controlled environment.

<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Ihsan: computer vision, NLP, edge AI" />
</p>

<h4 align="center">I build AI that runs on a laptop, and test it against simple baselines.</h4>

<!--
  Every badge below is used by a project on this page. Every number on a card
  comes from that project's own README, report or test run.
-->

<div align="center">
  <img src="https://img.shields.io/badge/Python-0A0E1F?style=for-the-badge&logo=python&logoColor=4ECDC4" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-0A0E1F?style=for-the-badge&logo=pytorch&logoColor=A78BFA" alt="PyTorch" />
  <img src="https://img.shields.io/badge/ONNX%20Runtime-0A0E1F?style=for-the-badge&logo=onnx&logoColor=E2E8F0" alt="ONNX Runtime" />
  <img src="https://img.shields.io/badge/Hugging%20Face-0A0E1F?style=for-the-badge&logo=huggingface&logoColor=A78BFA" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/OpenCV-0A0E1F?style=for-the-badge&logo=opencv&logoColor=4ECDC4" alt="OpenCV" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/FastAPI-0A0E1F?style=for-the-badge&logo=fastapi&logoColor=4ECDC4" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Ollama-0A0E1F?style=for-the-badge&logo=ollama&logoColor=E2E8F0" alt="Ollama" />
  <img src="https://img.shields.io/badge/PostgreSQL-0A0E1F?style=for-the-badge&logo=postgresql&logoColor=38BDF8" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Flutter-0A0E1F?style=for-the-badge&logo=flutter&logoColor=38BDF8" alt="Flutter" />
  <img src="https://img.shields.io/badge/CUDA-0A0E1F?style=for-the-badge&logo=nvidia&logoColor=4ECDC4" alt="CUDA" />
</div>

<br />

### Hi, I'm Ihsan

Computer Science undergraduate from Indonesia. I work on computer vision and language models, and I run them locally: the chatbot and the robot below need no cloud AI service.

I also shoot photos, work on audio, and build mobile apps.

Open to internships and collaborations in Edge AI / MLOps: [📧](mailto:huftrash@gmail.com).

<!--
  Two details worth adding once you want them public, since a recruiter filters on both:
    1. University: "Computer Science undergraduate at <University>, Indonesia"
    2. Availability: "Open to internships ... available <month year> to <month year>"
-->

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [neutral](https://github.com/Ihsan-p1/neutral)

**Marks loaded wording in news, one sentence at a time.**

I fine-tuned DeBERTa-v3 and serve it through FastAPI and ONNX Runtime, with no PyTorch in the image. Over 25 runs it averages 0.848 macro F1, against 0.742 for a TF-IDF baseline. It is much weaker on other news sources, so the API sends its test scores along with every prediction.

![Python](https://img.shields.io/badge/Python-0A0E1F?style=flat-square&logo=python&logoColor=4ECDC4)
![PyTorch](https://img.shields.io/badge/PyTorch-0A0E1F?style=flat-square&logo=pytorch&logoColor=A78BFA)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-0A0E1F?style=flat-square&logo=onnx&logoColor=E2E8F0)
![FastAPI](https://img.shields.io/badge/FastAPI-0A0E1F?style=flat-square&logo=fastapi&logoColor=4ECDC4)

</td>
<td width="50%" valign="top">

### [MediSight-AI](https://github.com/Ihsan-p1/MediSight-AI)

**Reads emotion and drowsiness from a webcam.**

My emotion network beats ResNet18, 0.595 to 0.533 macro F1. The drowsiness network first reported 99.97%, because the same people were in train and test. I separated them and measured again. An eye-closure signal calibrated for each person now beats it, 0.760 to 0.690.

![Python](https://img.shields.io/badge/Python-0A0E1F?style=flat-square&logo=python&logoColor=4ECDC4)
![PyTorch](https://img.shields.io/badge/PyTorch-0A0E1F?style=flat-square&logo=pytorch&logoColor=A78BFA)
![OpenCV](https://img.shields.io/badge/OpenCV-0A0E1F?style=flat-square&logo=opencv&logoColor=4ECDC4)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Echo](https://github.com/Ihsan-p1/Echo)

**A robot that listens, looks, then answers.**

Whisper hears, YOLO11 sees, and Llama 3.2 3B replies, all on a laptop, while a Raspberry Pi 4 runs the camera, audio and motors. No LLM command reaches a motor without passing a three-layer safety gate. The gate's module has 75 tests, run in CI.

![Python](https://img.shields.io/badge/Python-0A0E1F?style=flat-square&logo=python&logoColor=4ECDC4)
![PyTorch](https://img.shields.io/badge/PyTorch-0A0E1F?style=flat-square&logo=pytorch&logoColor=A78BFA)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%204-0A0E1F?style=flat-square&logo=raspberrypi&logoColor=38BDF8)
![CUDA](https://img.shields.io/badge/CUDA-0A0E1F?style=flat-square&logo=nvidia&logoColor=4ECDC4)

</td>
<td width="50%" valign="top">

### [Sentra](https://github.com/Ihsan-p1/Sentra)

**Compares how news outlets covered the same election.**

A chatbot over English-language news about the 2024 Indonesian election. It runs on a 3B model through Ollama and lists its sources next to every answer. It also looks for made-up claims in its own answers. I labelled 152 sentences to test that check, and so far it is about as good as a plain keyword rule.

![Python](https://img.shields.io/badge/Python-0A0E1F?style=flat-square&logo=python&logoColor=4ECDC4)
![Ollama](https://img.shields.io/badge/Ollama-0A0E1F?style=flat-square&logo=ollama&logoColor=E2E8F0)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0E1F?style=flat-square&logo=postgresql&logoColor=38BDF8)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [InfraSight](https://github.com/Ihsan-p1/InfraSight)

**Estimates a pothole's size and repair cost from one photo.**

YOLOv8-Seg outlines the hole, and an object of known size in the frame turns pixels into centimetres. On 24 holes the area is off by a median 13%, against outlines drawn by hand. It still misses many holes: 22 of 48 in its own test photos.

![Python](https://img.shields.io/badge/Python-0A0E1F?style=flat-square&logo=python&logoColor=4ECDC4)
![OpenCV](https://img.shields.io/badge/OpenCV-0A0E1F?style=flat-square&logo=opencv&logoColor=4ECDC4)
![PyTorch](https://img.shields.io/badge/PyTorch-0A0E1F?style=flat-square&logo=pytorch&logoColor=A78BFA)

</td>
<td width="50%" valign="top">

### [TepiLog](https://github.com/Ihsan-p1/TepiLog)

**Photos organised by place, not by people.**

Every location keeps its own timeline, ordered by the capture date stored in the photo. Flutter app, Node and PostGIS backend, rotating refresh tokens with reuse detection, and tests in CI.

![Flutter](https://img.shields.io/badge/Flutter-0A0E1F?style=flat-square&logo=flutter&logoColor=38BDF8)
![Node.js](https://img.shields.io/badge/Node.js-0A0E1F?style=flat-square&logo=nodedotjs&logoColor=4ECDC4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0E1F?style=flat-square&logo=postgresql&logoColor=38BDF8)

</td>
</tr>
</table>

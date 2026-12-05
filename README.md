# 5G-IDS — Machine Learning-Based Intrusion Detection for 5G Networks

<p align="center">
  <strong>Real-time network traffic monitoring and anomaly detection in a 5G test environment</strong>
  <br />
  Packet capture · Traffic feature extraction · Machine Learning · Streamlit dashboard
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" />
  <img alt="Streamlit" src="https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?logo=streamlit&logoColor=white" />
  <img alt="Machine Learning" src="https://img.shields.io/badge/AI-Machine%20Learning-7B61FF" />
  <img alt="Domain" src="https://img.shields.io/badge/Domain-5G%20%7C%20Cybersecurity-0A7EA4" />
  <img alt="Status" src="https://img.shields.io/badge/Status-Academic%20Prototype-orange" />
</p>

---

## Overview

**5G-IDS** is an academic cybersecurity project that explores Machine Learning-based intrusion and anomaly detection in a controlled 5G network environment. It implements a workflow that starts with network traffic capture, transforms packets into time-window-based traffic features, applies detection models, and presents monitoring results through an interactive Streamlit dashboard.

The prototype focuses on identifying abnormal traffic patterns associated with **SYN Flood, UDP Flood, and ICMP Flood** scenarios. It supports both traffic replay and live traffic capture for experimental observation.

> **Project scope:** 5G-IDS is a research and learning prototype. It is not a production-grade security appliance and does not automatically prevent or block attacks. Run traffic-generation and capture experiments only in an isolated environment that you own or are explicitly authorized to test.

## Key Features

- **Network traffic capture:** collect traffic and store packet captures in PCAPNG format.
- **QoS measurement:** collect network quality indicators through the provided shell script.
- **Feature engineering:** aggregate packets over time windows and build a dataset for detection.
- **Machine Learning detection:** experiment with Random Forest, Isolation Forest, and an Autoencoder.
- **Attack-scenario analysis:** study SYN Flood, UDP Flood, and ICMP Flood traffic patterns in a controlled lab.
- **Live monitoring:** visualize incoming traffic and detection status through a Streamlit dashboard.
- **Traffic replay:** replay previously prepared traffic to reproduce and inspect detection scenarios.
- **Model evaluation:** examine precision, recall, and F1-score, including an evaluation scenario based on an attack excluded from training.

## Dashboard Preview

The following screenshots were captured from the running project.

### 1. Live anomaly detection — attack scenario

The dashboard reports an attack classification and displays the current packet rate and traffic indicators.

![5G-IDS dashboard showing an attack detection alert](assets/screenshots/01-live-attack-detection.png)

### 2. Live packet capture

Terminal output from the live capture process, showing traffic measurements and the detector's normal/attack classifications.

![Live traffic capture terminal output](assets/screenshots/02-live-capture-terminal.png)

### 3. Normal traffic monitoring

Dashboard state during a normal-traffic observation window.

![5G-IDS dashboard showing normal traffic](assets/screenshots/03-normal-traffic-monitoring.png)

### 4. Detection history

A sample of the dashboard's recorded prediction data, including the traffic source, predicted class, packet count, and extracted ratios.

![5G-IDS detection history table](assets/screenshots/04-detection-history.png)

## System Workflow

```text
          5G Test Environment
                   |
                   v
          Network Traffic Capture
                   |
                   v
       Time-Window Feature Extraction
                   |
                   v
          Dataset Preparation
                   |
                   v
       Machine Learning Detection
                   |
                   v
       Streamlit Monitoring Dashboard
          |                 |
          v                 v
     Live Capture       Traffic Replay
```

## Machine Learning Approaches

The project explores three complementary detection approaches:

| Model | Learning approach | Purpose |
|---|---|---|
| Random Forest | Supervised learning | Classify traffic using labelled examples |
| Isolation Forest | Unsupervised anomaly detection | Identify observations that differ from normal traffic patterns |
| Autoencoder | Neural-network-based reconstruction | Explore anomalies through reconstruction error |

The evaluation workflow uses **precision, recall, and F1-score**. Results should always be interpreted in the context of the dataset, feature extraction method, traffic scenarios, and experimental setup used for each run.

## Repository Structure

```text
5g-ids/
├── captures/                 # Packet captures and related capture data
├── dashboard/                # Streamlit dashboard and live/replay interface
├── features/                 # Traffic aggregation and feature extraction
├── ml/                       # Model training and evaluation
├── capture.sh                # Network traffic capture script
├── measure_qos.sh            # QoS measurement script
├── requirements.txt          # Python dependencies
└── README.md
```

## Requirements

- Linux environment recommended for the supplied shell scripts.
- Python 3 and `pip`.
- Git.
- Required system capture utilities used by the capture workflow.
- Appropriate privileges to capture traffic on the selected interface.
- An isolated 5G test environment or suitable traffic captures.

The exact system-level capture dependencies depend on the tools configured in the scripts. Make sure they are installed and available in your `PATH` before starting a capture.

## Installation

```bash
git clone https://github.com/iheb12-op/5g-ids.git
cd 5g-ids

python3 -m venv venv
source venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Running the Project

Run the following steps from the repository root unless stated otherwise.

### 1. Capture network traffic

```bash
chmod +x capture.sh measure_qos.sh
./capture.sh
```

### 2. Measure QoS

```bash
./measure_qos.sh
```

### 3. Build the feature dataset

```bash
python3 features/build_dataset.py
```

### 4. Train and evaluate the models

```bash
python3 ml/train.py
```

### 5. Launch the dashboard

```bash
cd dashboard
streamlit run app.py
```

Open the local URL printed by Streamlit in your browser. The default address is usually:

```text
http://localhost:8501
```

> **Note:** The capture files, generated datasets, and serialized model files may be created locally and are not necessarily included in the Git repository. Complete the required data preparation and model-training steps before using dashboard functions that depend on those artifacts.

## Experimental Scenarios

The project is designed to support controlled observations of:

- Normal traffic.
- SYN Flood traffic.
- UDP Flood traffic.
- ICMP Flood traffic.
- An evaluation scenario excluded from the model's training data, where the configured dataset and training workflow support it.

Use only isolated lab systems and controlled traffic sources. Do not run flood or load-generation experiments against public networks or third-party infrastructure.

## Limitations and Future Improvements

This prototype is intended for academic experimentation. Its detection quality depends on the representativeness of the training data, the selected features, and the traffic conditions. A result obtained in a virtual lab should not be treated as a guarantee of performance on a live 5G operator network.

Potential next steps include:

- Expanding the diversity and size of the 5G traffic dataset.
- Improving feature selection and model explainability.
- Adding more evaluation scenarios and repeatable benchmark reports.
- Improving dashboard usability and alert history management.
- Measuring detection latency and resource consumption under controlled workloads.

## Responsible Use

Use this project only for education, research, and authorized security testing. Obtain permission before capturing traffic, protect PCAP files because they may contain sensitive information, and keep attack simulations inside an isolated lab.

## Contributing

Suggestions and improvements are welcome. Please open an issue to describe a bug or proposed enhancement before submitting a pull request.

## License

No `LICENSE` file is currently present in the repository. Until a license is added, reuse and redistribution permissions are not explicitly granted.

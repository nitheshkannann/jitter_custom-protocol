# 📡 UDP Jitter Prediction & Adaptive Traffic Shaping

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff?style=flat&logo=pandas&logoColor=black)

An intelligent, AI-driven UDP client-server architecture designed to simulate realistic network conditions, predict upcoming network volatility (jitter spikes) using Deep Learning (LSTM), and automatically shape traffic to avoid congestion or packet drops.

## 🌟 Overview

Real-time applications (VoIP, gaming, video streaming) suffer heavily from network jitter and packet loss. Traditional systems react *after* network degradation occurs. This project takes a proactive approach: 
It continuously monitors network features (RTT, Delay, Jitter, Packet Loss) over a sliding window and uses a trained **Long Short-Term Memory (LSTM)** neural network to **forecast network spikes before they hit**. When a spike is predicted, the sender autonomously throttles its transmission rate to ensure stability.

---

## 🏗️ System Architecture

The project operates in two main modes: **Data Collection/Training Mode** and **Real-time Adaptive Mode**.

```mermaid
graph TD
    subgraph "Real-Time Adaptive System"
        S[Realtime Sender] -->|UDP Packets| R[Network Simulator/Receiver]
        R -->|ACK| S
    end

    subgraph "Inference Pipeline"
        S --> |Extract Features| W[Sliding Window Buffer]
        W --> |[rtt, delay, jitter, loss]| M((LSTM Model))
        M --> |Spike Probability| D{Hybrid Decision Logic}
        D --> |Score > 0.26| T[Throttle Send Rate]
        D --> |Score <= 0.26| N[Normal Send Rate]
    end
    
    T -.-> S
    N -.-> S
```

---

## ✨ Key Features

- **🌐 Realistic Network Simulation:** Configurable artificial latency, packet loss, and sustained "spike episodes" to emulate harsh network environments.
- **🧠 Deep Learning Integration:** Employs a robust 2-layer LSTM designed specifically for sequenced, time-series network telemetry.
- **⚡ Real-time Inference:** Executes lightning-fast forward passes on a live sliding window of the last 20 network packets.
- **🛡️ Hybrid Decision Engine:** Blends LSTM probability with real-time heuristic jitter metrics for extremely sensitive and accurate throttling.
- **📊 Detailed Visualizations:** Built-in tools for plotting RTT, Jitter, Model Probability, and final AI decisions over time.

---

## 📦 Project Components

| Component | Description |
|-----------|-------------|
| `receiver.py` | UDP Server acting as a network obstacle course. Simulates baseline delays, randomized loss, and probabilistic sustained "jitter spikes". |
| `sender.py` | Raw UDP Client. Pings the receiver, measures telemetry (RTT/delay), and logs data to `sender_log.csv` for training. |
| `logger.py` | Thread-safe CSV logging utility. |
| `preprocess.py`| Prepares raw network logs. Cleans data, dynamically labels structural spikes, normalizes arrays, and outputs `.npy` tensor datasets. |
| `train.py` | PyTorch training pipeline. Uses `BCEWithLogitsLoss` class-weighting and learning rate scheduling to train the LSTM on heavily imbalanced network data. |
| `model.py` | Defines the `JitterLSTM` architecture (Input→LSTM→FC→Logits). |
| `realtime_sender.py`| **The Core Application**. A multi-threaded, AI-driven adaptive client that dynamically shapes its baud rate based on the LSTM's live predictions. |
| `plot_graphs.py` | Renders beautiful Matplotlib graphs from the real-time runtime log. |

---

## 🚀 Installation & Getting Started

### 1. Requirements
Ensure you have Python 3.10+ installed. Install the necessary dependencies:

```bash
pip install torch numpy pandas matplotlib
```

### 2. Simulating & Generating Data
To train the model, you first need data. Run the receiver, then run the basic sender for a few minutes to generate a rich `sender_log.csv`:

```bash
# Terminal 1: Start the simulator
python receiver.py

# Terminal 2: Ping the simulator and log results
python sender.py
```
*(Press `Ctrl+C` to stop the sender after ~2 minutes).*

### 3. Preprocessing & Training
Convert the raw telemetry into a labeled sliding-window format and train the model.

```bash
# Generate X_dataset.npy and y_dataset.npy
python preprocess.py

# Train the LSTM architecture
python train.py
```
*The script will automatically handle severe class imbalances and save the best checkpoint as `model.pth`.*

### 4. Running the Real-Time AI Sender
Start the adaptive UDP system. It will load `model.pth`, maintain a sliding buffer of network state, and throttle itself when danger is detected.

```bash
# Terminal 1: Keep the receiver running
python receiver.py

# Terminal 2: Run the AI sender
python realtime_sender.py
```

Watch the terminal output. You will see the AI output its live prediction scores. When `Hybrid score > 0.26`, it automatically throttles the traffic interval to `50ms`, returning to `20ms` when the network stabilizes.

### 5. Visualization
After stopping the `realtime_sender.py`, plot the session's performance:
```bash
python plot_graphs.py
```

---

## 🧠 Model Specifications

- **Architecture:** `LSTM Encoder -> Dense Classifier`
- **Layers:** 2 Stacked LSTM layers (Hidden dimension: 64)
- **Input Features:** `[RTT, Delay, Jitter, Packet Loss]`
- **Window Size:** `20` packets
- **Prediction Target:** Forecast a sustained jitter spike occurring within the next 15 packets.
- **Evaluation Metric:** F1-Score & Recall priority (False positives are penalized less than missed packet drops).

---
*Built as a Proof of Concept for Autonomous AI-Driven Networking.*

# 🚀 Dynamic Pricing using Reinforcement Learning (PPO)

## 📌 Project Overview
This project implements a **Dynamic Pricing System using Deep Reinforcement Learning (DRL)** to optimize product pricing in e-commerce platforms.

The system uses **Proximal Policy Optimization (PPO)** to dynamically adjust prices based on user behavior, competitor pricing, and inventory conditions, enabling real-time adaptive pricing.

---

## 🎯 Objectives
- Maximize **Revenue (GMV)**
- Improve **Conversion Rate (CVR)**
- Optimize **Inventory Turnover**
- Enable **real-time pricing decisions**

---

## 🧠 Key Contributions
- Designed a **custom RL environment**
- Implemented **continuous pricing action space (-20% to +20%)**
- Developed a **multi-objective reward function**
- Compared **5 pricing strategies (CPP, CFP, DQN, A2C, PPO)**
- Achieved **~10% improvement in GMV**

---

## 🏗️ System Architecture

Dataset → Custom Environment → PPO Agent → Price Adjustment → Reward → Policy Update

---

## 📊 State Space (11 Features)

| Category | Features |
|--------|---------|
| User Behavior | CTR, ACD |
| Purchase History | RR, AOV, PF |
| Competitor Data | CAP, PD, CPAF |
| Inventory | ITD, SR, ID |

---

## ⚙️ Action Space
Continuous value:
[-0.2, +0.2]

➡️ Represents price change from -20% to +20%

---

## 🧮 Reward Function

R_t = αR_GMV + βR_CVR + γR_INV

- GMV → Revenue
- CVR → Conversion Rate
- INV → Inventory penalty

---

## 🤖 Model Details

- Algorithm: **PPO (Proximal Policy Optimization)**
- Framework: **Stable-Baselines3**
- Backend: **PyTorch**
- Network: **MLP (3 layers, 64 neurons)**

### Hyperparameters

| Parameter | Value |
|----------|------|
| Learning Rate | 3e-4 |
| Gamma | 0.95 |
| Batch Size | 64 |
| Epochs | 10 |
| Clip Range | 0.2 |

---

## 🔬 Model Comparison (5 Models)

| Model | Type | Description | Performance |
|------|------|------------|------------|
| CPP | Rule-based | Fixed margin pricing | ❌ Lowest |
| CFP | Heuristic | Follows competitor pricing | ❌ Low |
| DQN | RL (Discrete) | Q-learning pricing | ⚠️ Moderate |
| A2C | RL (Continuous) | Actor-Critic method | ⚠️ Good |
| PPO | RL (Advanced) | Stable optimization | ✅ Best |

---

## 📊 Results

### Apparel Category

| Strategy | GMV Growth (%) | CVR (%) | Inventory Days | Response Time |
|---------|--------------|--------|---------------|--------------|
| CPP | 0.0 | 2.1 | 42 | 1440 min |
| CFP | 5.8 | 2.3 | 38 | 60 min |
| DQN | 8.2 | 2.5 | 35 | 30 min |
| A2C | 9.1 | 2.6 | 33 | 25 min |
| PPO | **10.3** | **2.8** | **31** | **18 min** |

---

### 3C Category

| Strategy | GMV Growth (%) | CVR (%) | Inventory Days | Response Time |
|---------|--------------|--------|---------------|--------------|
| CPP | 0.0 | 1.8 | 42 | 1440 min |
| CFP | 4.2 | 2.0 | 40 | 50 min |
| DQN | 6.5 | 2.2 | 37 | 25 min |
| A2C | 7.8 | 2.3 | 34 | 20 min |
| PPO | **9.5** | **2.5–3.8** | **31** | **15 min** |

---

## 🧠 Key Insights

- PPO gives **highest revenue improvement**
- Improves **conversion rate**
- Reduces **inventory holding time**
- More **stable than DQN and A2C**
- Fastest decision-making

---

## 🔍 Why PPO?

- Stable training (clipped objective)
- Handles continuous pricing
- Balances multiple objectives
- Avoids instability of DQN and oscillation of A2C

---

## 📉 Ablation Study

- Removing competitor data → performance drop  
- Single reward → imbalance  
- Replacing PPO → unstable training  

---

## 💡 Advantages

- Real-time pricing
- Multi-objective optimization
- Scalable solution
- Data-driven decisions

---

## ⚠️ Limitations

- Synthetic dataset
- Requires tuning
- Cold-start problem
- Single-agent setup

---

## 🌍 Applications

- E-commerce pricing
- Flash sales
- Inventory optimization
- SaaS pricing
- Cross-border pricing

---

## 🛠️ Tech Stack

- Python  
- PyTorch  
- Stable-Baselines3  
- Gymnasium  
- Pandas / NumPy  
- Streamlit  

---

## ▶️ How to Run

```bash
git clone https://github.com/your-username/dynamic-pricing-rl.git
cd dynamic-pricing-rl
pip install -r requirements.txt
python train.py
streamlit run app.py

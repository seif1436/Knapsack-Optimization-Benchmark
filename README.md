# 🎒 0/1 Knapsack Problem Optimization Benchmark

## 📌 Project Overview
This project presents a comprehensive comparative study of **10 Meta-heuristic Algorithms** to solve the **0/1 Knapsack Problem** (NP-Hard). The goal is to maximize profit while satisfying weight constraints using advanced optimization techniques.

The project implements a **Smart Penalty Function** and a **Binary Transformation Technique** to adapt continuous swarm algorithms (like PSO and GWO) for discrete binary problems.

## 🚀 Algorithms Implemented
We utilized the `Mealpy` library to benchmark the following algorithms:
1.  **GA** (Genetic Algorithm) - *The Champion 🏆*
2.  **SMA** (Slime Mould Algorithm)
3.  **DE** (Differential Evolution)
4.  **PSO** (Particle Swarm Optimization)
5.  **GWO** (Grey Wolf Optimizer)
6.  **WOA** (Whale Optimization Algorithm)
7.  **ABC** (Artificial Bee Colony)
8.  **SA** (Simulated Annealing) - *The Fastest ⚡*
9.  **HHO** (Harris Hawks Optimization)
10. **BA** (Bat Algorithm)

## 📊 Key Results (Dashboard)
After running the simulation for **200 Epochs** with **100 Population Size** over **5 independent runs**, the results were as follows:

![Optimization Dashboard](results_dashboard.png)

### 🏆 Executive Summary:
| Rank | Algorithm | Best Value | Stability (Std Dev) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **GA** | **4147** | **7.8** | Most Accurate & Stable |
| **2** | **SMA** | 4104 | 50.0 | High Accuracy, Slow Speed |
| **3** | **DE** | 4087 | 54.4 | Balanced Choice |
| ... | ... | ... | ... | ... |
| **10** | **SA** | 3482 | 175.9 | Fastest (0.16s) but Unstable |

## 🛠️ Technical Details
* **Language:** Python 3.x
* **Libraries:** `Mealpy`, `NumPy`, `Pandas`, `Matplotlib`, `Seaborn`.
* **Technique:** Thresholding Mechanism (`x > 0.5 ? 1 : 0`) for binary conversion.
* **Constraint Handling:** Smart Penalty Function to penalize infeasible solutions without discarding them.
Colab-Link
* https://colab.research.google.com/drive/11t-QL4LdiZT6Do0SVLL0vDP3RliatyJ3#scrollTo=K55CfbDnsmnR

## 👨‍💻 Author
**Seif El-Din Mohamed**

* Backend Developer | .NET Stack

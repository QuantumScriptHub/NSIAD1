# NSIAD
### Efficient Neural System Identification with Adversarial Training for Anomaly Detection in Cyber-Physical Systems
![Static Badge](https://img.shields.io/badge/Apache-blue?style=flat&label=license&labelColor=black&color=blue)
![Static Badge](https://img.shields.io/badge/passing-green?style=flat&label=build&labelColor=black&color=green)
![Static Badge](https://img.shields.io/badge/passing-green?style=flat&label=circleci&labelColor=black&color=green)
![Static Badge](https://img.shields.io/badge/welcome-green?style=flat&label=PRs&labelColor=black&color=green)
![Static Badge](https://img.shields.io/badge/Python-green?style=flat&label=Language&labelColor=black&color=green)
## Overview
<p align="justify">
Efficient detection of anomalies in multivariate temporal signals is critical to ensuring the safe and reliable operation of modern Cyber-Physical Systems (CPSs). However, achieving both accuracy and robustness remains challenging, largely due to the scarcity of representative training data and the high sensitivity of existing models to data volatility and sensor noise. To overcome these limitations, we propose NSIAD—an efficient neural system identification framework for anomaly detection that captures nuanced temporal dynamics in CPSs and delivers robust performance with substantially reduced dependence on large-scale training datasets. NSIAD introduces three key components: (1) an attention‑driven self‑conditioning mechanism that enhances the robustness of multivariate feature representations; (2) a stability‑enhanced adversarial training strategy that promotes reliable convergence; and (3) the integration of model‑agnostic meta‑learning (MAML) to enable rapid adaptation in low‑data regimes. Extensive experiments on benchmark datasets show that NSIAD achieves consistently strong performance against the evaluated baselines while maintaining strong performance in data-scarce environments. Furthermore, the ablation study empirically demonstrates the contribution of each functional component in our approach.
</p>

## Architecture
<div style="display:flex; justify-content:space-between;">
  <img src="image/a.png" width="40%">
  <img src="image/b.png" width="55%">
</div>

## Getting Started
#### Install dependencies (with python 3.6) 
```shell
pip install -r requirements.txt
```
## Usage
#### Run the qualitative experiment
```shell
cd experiments
python qualitative_experiment.py
```
#### Run the PUMP experiment
```shell
cd experiments
python PUMP_experiement.py
```
#### Run the WADI experiment
```shell
cd experiments
python WADI_experiement.py
```
#### Run the SWAT experiment
```shell
cd experiments
python SWAT_experiement.py
```
## Dataset
All dataset zip files are available in the [datasets](./datasets)
 folder of our repository. Simply clone our code, and you'll find the relevant dataset processing scripts there for easy usage.
## License
This project is under the Apache 2.0 license. See [LICENSE](./LICENSE.md) for details.



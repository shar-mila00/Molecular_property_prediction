# Molecular Property Prediction using Deep Learning


# Overview

In order to predict properties of chemical structure at molecular level, I used Deep Learning in this mini project.
<br>
It demonstrates how AI / DL can assist in early-stage drug discovery by modeling relationships between molecular features and experimental measurements.


# Features

- SMILES : using RDKit to extract necessary features
- Neural network model built with PyTorch
- Training and evaluation using real dataset
- Visualization of training loss
- Prediction vs actual comparison


# Tech Stack that I used
- Python
- PyTorch
- RDKit
- Scikit-learn
- Matplotlib


# requirements.txt
- torch
- pandas
- scikit-learn
- matplotlib
- rdkit-pypi


# Dataset
- Delaney dataset (processed)
- It contains molecular SMILES and solubility values


# Installation

- git clone https://github.com/your-username/molecular-property-prediction.git
- cd molecular-property-prediction
- pip install -r requirements.txt


# Result

- Training Loss Curve : Prediction vs Actual

  
# Sample Output
- Mean Squared Error (MSE): ~ ( 0.8–1.2 )


# Future Improvements

- Use Graph Neural Networks (GNN)
- Integrate protein features
- Can use real binding affinity datasets (PDBbind)



# Author
Sharmila Dev Nath

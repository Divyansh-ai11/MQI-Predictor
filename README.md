# MQI Predictor (Material Quality Index Predictor)

## Overview

The **MQI Predictor** is a machine learning project that estimates the **Material Quality Index (MQI)** of a material using only its **chemical composition (formula)** and **crystal structure**.

MQI is a composite score derived from important mechanical, electronic, and thermal properties such as bulk modulus, shear modulus, density, band gap, melting point, and formation energy.

The goal of this project is to **predict MQI for new materials without requiring expensive experimental measurements or simulations.**

---

## Problem Statement

Experimental measurement or computational simulation of material properties can be expensive and time-consuming.

This project aims to build a **machine learning model that predicts MQI from minimal information**, specifically:

* Material **chemical formula**
* **Crystal system**

This allows quick estimation of material quality during early-stage material discovery.

---

## Dataset

The model is trained using a dataset containing **5500 materials** with the following properties:

* `formula`
* `crystal_system`
* `spacegroup_number`
* `n_elements`
* `energy_above_hull_eV`
* `is_metal`
* `volume_A3`
* `nsites`
* various physical properties used to compute MQI

Target variable:

* **MQI (Material Quality Index)**

---

## Feature Engineering

Several derived features were created from the dataset:

* Packing density
* Volume per atom
* Stability index
* Symmetry score
* Element composition features extracted from the chemical formula

These features help approximate underlying mechanical and thermal properties of materials.

---

## Machine Learning Model

The project uses:

* **Random Forest Regressor**

Steps in the pipeline:

1. Parse chemical formulas into element features
2. Encode crystal systems
3. Generate additional structural features
4. Train regression model
5. Predict MQI for new materials

---

## Model Performance

After removing data leakage and training on composition-based features:

```
R² Score ≈ 0.17
```

While the score is modest, it is expected because the model predicts complex material properties using only composition and structure.

---

## Example Prediction

Input:

```
Formula: Fe2O3
Crystal System: Trigonal
```

Output:

```
Predicted MQI: 0.286
```

This represents a **moderate material quality score**, consistent with known properties of hematite.

##

---

## Usage

Run the notebook or script:

```
python mqi_predictor.py
```

The program will prompt for:

```
Formula of Material
Crystal Structure
```

Example:

```
Formula of Material: Fe2O3
Crystal Structure: trigonal
```

Output:

```
Predicted MQI: 0.286
```

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

---

## Limitations

* The model uses only composition and structural information.
* Mechanical and thermal properties are not directly available, making prediction challenging.
* Performance can be improved with additional domain-specific features.

---

## Future Improvements

* Incorporate atomic descriptors from the periodic table
* Use gradient boosting models (XGBoost / LightGBM)
* Add deep learning models for materials representation
* Improve feature engineering for composition-based descriptors

---

## Author

Developed as part of a **materials informatics and machine learning project** exploring AI-based material discovery.

---

## License

This project is open-source.

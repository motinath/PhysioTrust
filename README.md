# PhysioTrust: Context-Aware Reliability & Personalized Interpretation

## Project Overview
This project builds a software-based framework that evaluates the reliability of physiological data and enables safe, personalized health interpretation. It focuses on the question: *"Can this heart rate be trusted right now?"* rather than just calculating it.

## Architecture (Simplified)
-   **`main.ipynb`**: The single execution point. Running this notebook performs the entire experiment from loading data to signal cleaning, reliability scoring, and anomaly detection.
-   **`src/`**: Contains reusable logic modules (`data_loader`, `preprocessing`, `reliability_model`, etc.).
-   **`data/`**: Raw signal data (MIT-BIH).

## How to Run
1.  Activate environment: `venv\Scripts\activate`
2.  Start Jupyter: `jupyter notebook`
3.  Open `main.ipynb` (in the root folder).
4.  Run all cells top-to-bottom.

## Outputs
-   Results and plots are generated directly within `main.ipynb` to form a cohesive narrative.

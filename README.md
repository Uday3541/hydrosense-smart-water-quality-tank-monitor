# HydroSense — Smart Water Quality & Tank Monitor

## Overview
HydroSense is a real-time IoT water monitoring dashboard designed for smart campuses. It continuously monitors pH, TDS, and Turbidity against IS 10500 standards while dynamically computing tank storage levels.

## Key Features
- **IS 10500 Compliance Engine**: Automatically evaluates chemical parameters against Indian drinking standards.
- **Capacity Management**: Real-time volume calculation for water storage.
- **Interactive Visualizations**: Line graphs tracking parameter drift over time.

## How to Run
1. Install dependencies:
   `pip install -r requirements.txt`
2. Launch application:
   `streamlit run app.py`
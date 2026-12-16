
# AI-Powered Digital Process Twin for E-commerce Order Fulfilment

An end-to-end Data Science project combining Process Mining, Machine Learning, Deep Learning, and Discrete-Event Simulation to identify fulfilment bottlenecks, predict process outcomes, and evaluate operational improvements.

## Business Problem

E-commerce businesses face delivery delays, warehouse inefficiencies, and limited visibility into order fulfilment operations.

This project builds a Digital Process Twin to analyze order workflows, identify bottlenecks, explore predictive models, and simulate operational improvements before implementation.

## Objectives

- Discover actual fulfilment workflows using Process Mining.
- Identify operational bottlenecks and activity durations.
- Predict delivery delays using Machine Learning.
- Predict the next process activity using Deep Learning.
- Simulate warehouse capacity improvements using a Digital Process Twin.

## Tech Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Process Mining | PM4Py |
| Machine Learning | Scikit-learn, Random Forest |
| Deep Learning | TensorFlow, Keras, LSTM |
| Simulation | SimPy |
| Visualization | Matplotlib |

## Dataset

Synthetic e-commerce operational dataset containing:

- 5,000 orders
- 1,000 customers
- 3 warehouses
- 20 products
- 8,450 order items
- 30,460 process events

The dataset includes customer, order, inventory, warehouse, resource, and timestamped process-event information.

## Project Workflow

### 1. Data Preparation & Quality Analysis

- Integrated multiple CSV datasets.
- Checked missing values and duplicate records.
- Validated primary and foreign keys.
- Identified and corrected inconsistent event sequences.
- Reconciled missing cancellation events using documented synthetic timestamps.

### 2. Process Mining – PM4Py

- Converted event records into a process mining event log.
- Discovered fulfilment workflows.
- Visualized process paths and exception handling.
- Analyzed activity durations to identify bottlenecks.

**Key Finding:** Order packing emerged as the largest operational bottleneck, with an average activity duration of approximately 63 minutes.

### 3. Machine Learning – Delivery Delay Prediction

Developed a Random Forest classifier to predict delivery delays using order-level features.

| Metric | Result |
|---|---:|
| Accuracy | 49.6% |
| ROC-AUC | 0.48 |

The initial model showed limited predictive performance, indicating weak relationships between the available order-level features and delivery delays.

### 4. Deep Learning – Next Activity Prediction

Developed an LSTM model to learn sequential patterns in order fulfilment activities and predict the next process activity.

**Preliminary Test Accuracy: 96.9%**

Note: The random sequence-level split may place events from the same order in both training and testing sets. Further validation using order-level splitting is required.

### 5. Digital Process Twin – SimPy

Developed a discrete-event simulation to evaluate the impact of increasing packing capacity.

**Scenario Comparison**

| Metric | 1 Packing Station | 2 Packing Stations |
|---|---:|---:|
| Average Waiting Time | 78.66 min | 4.45 min |
| Average Completion Time | 140.93 min | 66.72 min |

**Key Insight:** Increasing packing capacity from one station to two resulted in a simulated 94.34% reduction in average waiting time.

## Key Business Insights

- Identified order packing as a major operational bottleneck.
- Analyzed fulfilment workflows and exception paths using process mining.
- Evaluated the predictive limitations of available order-level features.
- Explored sequential process prediction using LSTM.
- Quantified potential operational improvements through simulation.

## Limitations

- Dataset is synthetically generated and does not represent actual company operations.
- Initial Random Forest performance was limited.
- LSTM results require validation on completely unseen orders.
- Simulation currently focuses on the packing stage rather than the entire fulfilment network.

## Future Scope

- Incorporate additional operational features to improve delay prediction.
- Validate predictive models using order-level train-test splits.
- Extend simulation to inventory, dispatch, and delivery operations.
- Develop an interactive dashboard for operational monitoring.

## Skills Demonstrated

Python | SQL | Data Analysis | Process Mining | Statistical Analysis | Machine Learning | Deep Learning | Predictive Analytics | Process Simulation | Business Intelligence

---

**Project Domain:** E-commerce Operations & Supply Chain Analytics

**Project Type:** End-to-End Data Science & Digital Process Twin


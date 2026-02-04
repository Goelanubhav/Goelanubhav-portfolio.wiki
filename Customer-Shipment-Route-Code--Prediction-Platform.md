# Route Code Prediction Decision Platform  
**AI/ML-Powered Logistics**

The **Route Code Prediction Decision Platform** transforms logistics network path assignment from a slow, TMS-dependent process into an ML-powered instant decision engine. By replacing opaque Excel-based logic with a **Random Forest Classifier**, the system achieves **97%+ accuracy** while reducing decision time from **seconds to milliseconds**.

---

## 🛠 Functional Overview

The platform determines the **Route Code** for each shipment, which is the foundational data point driving **carrier selection, transit time, and fulfillment strategy**.

---

## 🚚 Logistics Network Mapping

The system categorizes shipments into specific structures based on the involvement of **3PLs (Third-Party Logistics)**:

| Code | Network Structure | Use Case |
|-----|------------------|----------|
| **O2C** | Mfg → 3PL(O) → Customer | Single 3PL at origin; standard outbound |
| **C2D** | Mfg → 3PL(D) → Customer | Single 3PL at destination; standard outbound |
| **D3C** | Mfg → Customer | No 3PL (Direct delivery to customer) |
| **O2D** | Mfg → 3PL(O) → 3PL(D) → Customer | Multi-leg; complex routing requirements |

---

## 📋 The Bottleneck (Problem Statement)

The legacy system relied on complex routing rules embedded in **Excel formulas and macros**, leading to critical challenges:

- **Sequential Bottleneck**: Processing 65,000 shipments took **72 hours per quarter**
- **Performance Lag**: During peak volume (200 shipments/hour), orders were queued, delaying shipment processing
- **Technical Debt**: Opaque logic buried in configuration tables required **4–5 days** for even minor changes

---

## 🧠 The ML Solution

The platform uses a **Random Forest Classifier** trained on **65,000 historical shipments**, leveraging five key attributes:

- Ship From Location  
- Ship To Country  
- Service Level  
- Shipping Preference  
- Inco Terms  

---

## 📊 Model Performance Comparison

After testing four algorithms on **13,000 unseen shipments**, Random Forest was selected for its superior performance:

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---------|----------|-----------|--------|----------|
| **Random Forest** | **97.20%** | **96.80%** | **97.5%** | **97.10%** |
| Gradient Boosting | 96.80% | 96.30% | 96.9% | 96.60% |
| Logistic Regression | 91.50% | 89.80% | 92.3% | 91.00% |
| Decision Tree | 89.30% | 87.20% | 90.1% | 88.60% |

---

## ⚡ Real-Time Prediction Pipeline

The entire prediction completes in **under 100ms**:

1. **Data Validation (10ms)**  
   Validates input attributes such as Site and Inco Terms  
2. **Feature Encoding (5ms)**  
   Converts categorical values to numeric representations (e.g., `USA → 13`)  
3. **ML Prediction (50ms)**  
   An ensemble of 100 trees determines the optimal route  
4. **Confidence Check (1ms)**  
   Auto-approves predictions with >70% confidence; otherwise flags for manual review  
5. **Database Update (20ms)**  
   Assigns the route or triggers the manual review workflow  

---

## 🌟 Business Benefits

| Metric | Legacy (TMS/Excel) | New ML Platform | Improvement |
|------|--------------------|-----------------|-------------|
| Decision Time | 4–10 seconds | <100ms | **98.8% Faster** |
| Throughput | Sequential / Limited | 100× Increase | Bottlenecks Eliminated |
| Order Release | Queued / Delayed | Instant Release | Streamlined Distribution |
| New Route Onboarding | 2–4 Weeks | 1 Week | **50% Faster** |
| Change Management | 1–2 Weeks | Days / Hours | Rapid Adaptation |

---

## 🚀 Key Features

- **Continuous Learning**: Quarterly retraining using newly validated shipments  
- **Fail-Fast Security**: Low-confidence or unknown values are routed for manual review  
- **Cost Avoidance**: Eliminates need for expensive TMS upgrades or additional licenses  
- **Shadow Mode Deployment**: Built stakeholder trust by validating predictions against human decisions before full rollout  

---

## 💻 Technology Stack

- **Language**: Python 3.10  
- **ML Framework**: scikit-learn v1.3.0  
- **Database**: PostgreSQL (Supabase)  
- **Data Tools**: Pandas, SQLAlchemy  
- **Model Persistence**: Joblib (pickle format)  

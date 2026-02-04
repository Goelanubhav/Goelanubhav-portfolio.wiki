# Customer Shipment Route Code Prediction Platform
AI/ML-Powered Logistics Automation

This platform transforms the route code assignment process from a slow, legacy TMS-dependent system into an **ML-powered instant decision engine**. It eliminates sequential bottlenecks in the supply chain by predicting logistics network paths with **97-99% accuracy** in under 100 milliseconds.

## 🛠 Functionality
The platform replaces opaque, Excel-based business logic and manual TMS configurations with a **Random Forest Classifier** trained on 65,000 historical shipments. 

*   **Instant Prediction:** The system processes five key attributes—**Ship From Location, Ship To Country, Service Level, Shipping Preference, and Inco Terms**—to determine the optimal route code.
*   **Real-Time Data Pipeline:** It utilizes a Python-based pipeline (scikit-learn, Pandas, and SQLAlchemy) to validate data, encode features, and execute predictions in a production environment.
*   **Automated Decisioning:** The system provides "Instant Order Release," meaning orders are no longer queued in the TMS for routing, preventing delays to distribution centers.

## 📋 Use Case
In the legacy system, shipments faced a "sequential bottleneck" where each order took 4-5 seconds to process, leading to 72 hours of processing time for 65,000 shipments. During peak periods (200 shipments/hour), this caused significant delays as distributors waited for orders to be released.

**New Workflow Example:**
1.  **Order Created:** An order is placed for a shipment from a manufacturing site in Japan (Ship From) to a customer with "Express" service and "CIP" Inco terms.
2.  **ML Prediction:** The system identifies a pattern (e.g., **O2C**: Manufacturing → 3PL Origin → Customer).
3.  **Confidence Check:** If the prediction confidence is **above 70%**, the route is auto-approved and assigned instantly.
4.  **Manual Exception:** If the system encounters an "unseen" or unknown value, it flags the shipment for **manual review** rather than making a bad prediction.

## 🌟 Benefits
*   **Massive Speed Increase:** Decision time was reduced from 8-10 seconds to **less than 100ms**, representing a 98.8% improvement in speed.
*   **Throughput Scalability:** The platform achieved a **100x increase in throughput**, remaining stable even during high-volume peak periods.
*   **Business Agility:** New route onboarding now takes **one week** instead of the 2-4 weeks required for legacy TMS configuration.
*   **Operational Savings:** The system avoids the need for expensive TMS license upgrades or performance tuning by offloading the routing logic to a standalone service.
*   **High Accuracy:** Validated against 13,000 unseen test shipments, the Random Forest model maintained a **97.2% F1-score**.

## 🚀 Key Features
*   **AI/ML Core:** Powered by a **Random Forest ensemble learning algorithm** selected for its superior performance over Gradient Boosting and Decision Trees.
*   **Confidence Scoring:** Every prediction undergoes a **Confidence Check (1ms)**; only high-confidence results are auto-approved, ensuring system reliability.
*   **Continuous Learning Loop:** The system monitors daily prediction volumes and includes a **quarterly retraining cycle** where new validated shipment data is merged with historical data to improve the model.
*   **Standalone Prediction Service:** Built with **Python 3.10** and a **PostgreSQL (Supabase)** database, the service is decoupled from the ERP to prevent brittle integrations.
*   **Shadow Mode Deployment:** The system was initially rolled out in "shadow mode" to build stakeholder trust by proving accuracy against human decisions before full implementation.
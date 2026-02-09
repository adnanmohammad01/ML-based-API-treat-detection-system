ML-Based API Threat Detection System
A proactive, real-time security framework designed to protect APIs from sophisticated web attacks such as SQL Injection (SQLi) and Cross-Site Scripting (XSS). This project shifts from traditional static validation to an intelligent, adaptive defense mechanism.
+2

🛡️ Key Features

Real-time Analysis: Immediate inspection of incoming payloads to block malicious requests before execution.
+1


Intelligent Alerting: Automated SMTP email notifications to administrators when critical threats are detected.


Forensic Logging: Captures granular details (IPs, headers, payloads) in structured logs for post-incident analysis.


Adaptive Defense: Uses a feedback loop to feed new attack patterns back into the training dataset to evolve against zero-day threats.

📂 Project Structure

app.py: Core FastAPI backend handling asynchronous requests.
+1


feature_extraction.py: Logic for tokenization, normalization, and TF-IDF vectorization of payloads.


train_and_save.py: Pipeline for training and exporting machine learning models.
+1


templates/ & static/: Frontend assets for the React.js user interface.


model/: Contains pre-trained Logistic Regression and Random Forest models.
+1

⚙️ Tech Stack

Frontend: React.js 


Backend: FastAPI 


Machine Learning: Scikit-Learn 


Database: SQLite 

📊 Model Performance
The system utilizes a dual-model approach to balance speed and accuracy:


Random Forest: 96% Accuracy (Superior for complex attack vectors).


Logistic Regression: 92% Accuracy (Ultra-lightweight for high-speed inference).

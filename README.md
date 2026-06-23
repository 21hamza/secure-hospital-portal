\# Secure Hospital Portal



\## Overview



Secure Hospital Portal (SHP) is a privacy-preserving healthcare platform that enables secure storage, communication, and analysis of sensitive medical information.



The system uses a distributed architecture consisting of an Application Server and a Resource Server. To protect patient privacy, medical datasets are encrypted using the Paillier Homomorphic Encryption scheme, allowing computations to be performed on encrypted data without exposing the underlying information.



The platform also incorporates RSA-based secure communication and machine learning models for disease risk prediction.



\---



\## Key Features



\* Secure patient and doctor interactions

\* RSA-secured communication between servers

\* Paillier Homomorphic Encryption for privacy-preserving computation

\* Disease risk prediction using machine learning models

\* Encrypted medical dataset processing

\* Request and report management system

\* Multi-server architecture



\---



\## System Architecture



Patient/Doctor

↓

Application Server

↓ RSA-Signed Requests

Resource Server

↓

Encrypted Medical Data

↓

Paillier Homomorphic Operations

↓

Machine Learning Predictions

↓

Results Returned Securely



\---



\## Technologies Used



\* Python

\* Flask

\* HTML

\* Machine Learning

\* RSA Cryptography

\* Paillier Homomorphic Encryption

\* CSV-based Data Storage



\---



\## Project Structure



```text

data/

datasets/

models/



app.py

main\_server.py

encrypt\_datasets.py

encryption\_utils.py

paillier\_ops.py

train\_models.py



index.html

run.bat

requirements.txt

```



\---



\## Running the Project



\### First-Time Setup



Run:



```bash

run.bat

```



The setup script will:



1\. Install required dependencies

2\. Encrypt the medical datasets

3\. Train the machine learning models

4\. Start the Application Server

5\. Start the Resource Server



The initialization process may take approximately 15–20 minutes.



After both server windows have started, wait approximately 10 seconds and open:



```text

http://127.0.0.1:5000

```



in your browser.



\### Subsequent Runs



After the initial setup:



1\. Start `app.py`

2\. Start `main\_server.py`

3\. Open:



```text

http://127.0.0.1:5000

```



\---



\## Machine Learning Models



The system includes predictive models for:



\* Breast Cancer Risk Assessment

\* Heart Disease Risk Assessment

\* Mental Health Risk Assessment

\* Genomic Disease Prediction



\---



\## Security Features



\* RSA-based secure communication

\* Paillier Homomorphic Encryption

\* Encrypted dataset storage

\* Separation of application and resource servers

\* Privacy-preserving computations on encrypted data



\---



\## My Contributions



\* Contributed to the design and implementation of a privacy-preserving healthcare platform.

\* Worked on integrating homomorphic encryption into the healthcare workflow.

\* Assisted in implementing secure communication between distributed servers.

\* Contributed to machine learning model integration and prediction workflows.

\* Participated in backend development, system integration, testing, and debugging.



\---



\## Academic Project



This project was developed as part of an academic study exploring secure healthcare systems, privacy-preserving machine learning, and encrypted medical data processing.




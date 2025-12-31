# ThreatGuard  
URL and File Threat Detection System

ThreatGuard is a Flask-based Information Security web application designed to detect malicious URLs and identify scam or fraudulent content in uploaded files.  
The project demonstrates core security concepts through rule-based and probabilistic classification techniques.

---

## 1. Project Overview

ThreatGuard analyzes:
- URLs to identify threats such as phishing, malware, defacement, or benign behavior
- Uploaded PDF and TXT files to detect scam or fraudulent textual content

This system is designed as an **academic prototype** to demonstrate how threat detection mechanisms operate in web-based security applications.

---

## 2. Key Features

- URL threat classification  
  (Benign, Phishing, Malware, Defacement, Unknown)

- Scam and fraud detection from uploaded files  
  (PDF and TXT supported)

- Web-based interface using Flask

- Lightweight local deployment

---

## 3. Algorithms and Security Concepts Used

The project applies the following Information Security concepts:

- Rule-based detection using keyword analysis and pattern matching  
- Probabilistic classification principles inspired by Naive Bayes  
- Input validation to prevent malformed or unsafe input  
- Secure file handling with controlled file type acceptance  

**Note:**  
This project focuses on conceptual understanding and academic clarity rather than production-level threat intelligence.

---

## 4. Technologies Used

- Python  
- Flask  
- HTML and CSS  
- PyPDF2  

---

## 5. Application Workflow

1. The user submits a URL or uploads a file through the web interface  
2. The server validates the input  
3. Detection logic analyzes patterns and keywords  
4. The system classifies the input and displays the result  

---

## 5. Future Improvemnts

1. Replace rule-based detection with trained machine learning models such as Naive Bayes or Logistic Regression to improve classification accuracy  

2. Integrate real-time threat intelligence APIs (e.g., VirusTotal, Google Safe Browsing) to validate URLs against live security databases  

3. Implement advanced feature extraction techniques for URLs, including lexical, host-based, and behavioral features  

4. Expand training datasets using publicly available phishing and malware datasets to enhance model reliability  

5. Add user authentication and activity logging to track scan history and improve system auditing  

6. Extend file scanning support to additional formats such as DOCX and email (.eml) files  

7. Deploy the application on a cloud platform to enable public access and scalability  

8. Apply security hardening measures such as rate limiting, file size restrictions, and secure sandboxing  

9. Introduce explainable detection results to provide users with reasons behind classifications  

10. Refactor the architecture into modular services with REST APIs for production-level deployment  

---

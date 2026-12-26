# Hi, I’m Sahil Birje 👋

**Software Engineer · Backend and AI/ML**

Final-year Computer Science and Engineering (AI & ML) student at A. P. Shah Institute of Technology, graduating in 2027. I build backend and real-time systems in Python, with applied machine learning on top.

**Open to entry-level SDE and AI/ML roles.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sahil_Birje-0A66C2?style=for-the-badge)](https://linkedin.com/in/sahil-birje13)
[![Email](https://img.shields.io/badge/Email-Contact_me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sahilbirje13@gmail.com)

---

## 🚀 Featured projects

### 🛡️ [CheckIt](https://github.com/sahil-b13/checkit) · [Live demo](https://checkit-api-k0t7.onrender.com)
**Attendance irregularity and proxy detection platform, built at the 24-hour Srujan 2026 hackathon with Gaurav Kshirsagar, Pranay Bhere and Kalash Pandey.** It checks attendance records against gate logs and device identity, then flags suspicious cases with evidence for a human to review.

- **Detection:** 17 rules, robust z-score baselines, buddy-pair lift analysis, Isolation Forest and Louvain graph clustering.
- **ML ranking:** gradient-boosted case ranking with ROC-AUC 0.99, against 0.66 for rules alone, on held-out people.
- **Results:** caught 37 of 39 planted proxy scenarios and cleared 13 of 14 legitimate look-alikes. All results are on synthetic data.
- **Security:** 20-second signed QR codes, passkeys, role-based access and a hash-chained audit log, with 55 tests in CI.
- **LLM summaries:** people are pseudonymised, and a summary is discarded if it quotes a number missing from the evidence.

**Stack:** `Python` `FastAPI` `React` `PostgreSQL` `scikit-learn` `WebAuthn` `Groq`

### 💬 [Hinglish Moderation Platform](https://github.com/sahil-b13/hinglish-mod-platform)
**Real-time content moderation for Hindi-English code-mixed chat.**

- **Pipeline:** Kafka producer and consumer, Redis state storage and Docker Compose setup.
- **Spam detection:** SimHash fingerprints and Union-Find clustering to catch coordinated campaigns. A small hand-built test set gave 100% recall with no false merges at thresholds 13–17.
- **Abuse control:** per-user trust scoring and Redis sliding-window rate limiting, tuned by simulation.
- **Human in the loop:** a Streamlit review panel exports moderator corrections as labelled training data.
- **Model:** a rule-based classifier with a 24-case adversarial set, plus fine-tuning scripts for HingBERT, HingRoBERTa and MuRIL.

**Stack:** `Python` `Kafka (Redpanda)` `Redis` `Docker` `Streamlit` `Hugging Face`

### 🎣 [PhishGuard](https://github.com/sahil-b13/PhishGuard)
**Real-time Gmail phishing detector, built for an AI/ML & Cybersecurity Hackathon.**

- **Architecture:** Chrome extension, FastAPI backend and a WebSocket live feed.
- **Detection:** 6 engines covering email content, URLs, attachments and AI-generated text.
- **Risk scoring:** weighted 0–100 score with minimum thresholds for critical signal combinations.
- **Attack insight:** classifies BEC, spear phishing and credential harvesting, with explanations from a local LLM.
- **Analytics:** campaign clustering, multi-stage attack-chain tracking and a React/TypeScript dashboard.

**Stack:** `Python` `FastAPI` `JavaScript` `TypeScript` `React` `SQLite` `Ollama`

---

## 🧩 Tech stack

| Category | Skills and tools |
|---|---|
| **💻 Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/C-5C6BC0?style=for-the-badge&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge) |
| **🤖 AI / ML** | ![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge) ![NLP](https://img.shields.io/badge/NLP-8E44AD?style=for-the-badge) ![LLM Apps](https://img.shields.io/badge/LLM_Apps-FF69B4?style=for-the-badge) ![Anomaly Detection](https://img.shields.io/badge/Anomaly_Detection-1E88E5?style=for-the-badge) ![Gradient Boosting](https://img.shields.io/badge/Gradient_Boosting-EA5B2A?style=for-the-badge) ![Isolation Forest](https://img.shields.io/badge/Isolation_Forest-228B22?style=for-the-badge) ![Clustering](https://img.shields.io/badge/Clustering-F97316?style=for-the-badge) ![Model Evaluation](https://img.shields.io/badge/Model_Evaluation-6D28D9?style=for-the-badge) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge) ![Ollama](https://img.shields.io/badge/Ollama-222222?style=for-the-badge&logo=ollama&logoColor=white) |
| **📊 Data** | ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Statistics](https://img.shields.io/badge/Statistics-10B981?style=for-the-badge) ![Web Scraping](https://img.shields.io/badge/Web_Scraping-DC2626?style=for-the-badge) ![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-3B7A57?style=for-the-badge) |
| **🌐 Web & Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-222222?style=for-the-badge&logo=express&logoColor=white) ![REST API](https://img.shields.io/badge/REST_API-01579B?style=for-the-badge) ![WebSockets](https://img.shields.io/badge/WebSockets-334155?style=for-the-badge) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white) |
| **💾 Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white) |
| **⚙️ Tools & Cloud** | ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white) |
| **🧩 Core CS** | ![Data Structures](https://img.shields.io/badge/Data_Structures-2563EB?style=for-the-badge) ![Algorithms](https://img.shields.io/badge/Algorithms-7C3AED?style=for-the-badge) ![OOP](https://img.shields.io/badge/OOP-059669?style=for-the-badge) ![DBMS](https://img.shields.io/badge/DBMS-D97706?style=for-the-badge) ![Operating Systems](https://img.shields.io/badge/Operating_Systems-E11D48?style=for-the-badge) ![Computer Networks](https://img.shields.io/badge/Computer_Networks-0EA5E9?style=for-the-badge) |

---

## 🌱 Internships and experience

### Freelance WordPress Developer · Krisia Estates
*Jan 2026 – Feb 2026 · Mumbai (Hybrid)*
- Built a [Dubai real estate website](https://krisiaestates.com/) from scratch, independently, with responsive property showcase pages.
- Handled the whole delivery: client requirements, planning, design, content, testing and deployment.

### WordPress Developer Intern · Casa Del Cheese
*Sep 2025 – Oct 2025 · Remote*
- Built six pages for the Casa Del Cheese Academy website using only the core block editor, with no templates or Elementor.
- Created a TagMango page showcasing the academy’s online offerings.

### Graphic Design and Data Analysis Intern · Flying Stone Films
*Jun 2023 – Jul 2023 · Mumbai (Hybrid)*
- Scraped and structured IMDb review data with Python and BeautifulSoup for marketing research.
- Designed graphics and mock-ups, and built front-end interfaces while learning React.js.

---

## 🏆 Hackathons and achievements

- ⭐ **Top 16, HACKUP 2026 (24-hour national-level hackathon):** competed with Team Sigmoid at A. C. Patil College of Engineering, Navi Mumbai (April 2026).
- **Srujan 2026, 24-hour Mega Hackathon:** built CheckIt for the smart attendance problem statement (PS18) at B. K. Birla College, Kalyan, with L&T EduTech.
- **AI/ML & Cybersecurity Hackathon:** built PhishGuard.
- **Internal Hackathon 2024:** Team Leader.
- **Internal Hackathon 2023:** Team Leader.
- **Web Development Competition, Khar Education Society:** participant.
- **Diploma industry project:** developed an industrial project as my final-year project.

---

## 📜 Certifications

| Certification | Period |
|---|---|
| Cloud Virtual Internship, AICTE–EduSkills (AWS Academy curriculum) | Oct – Dec 2025 |
| AI-ML Virtual Internship, AICTE–EduSkills (supported by Google for Developers) | Jul – Sep 2025 |
| Network Security Associate Virtual Internship, AICTE–EduSkills (supported by Fortinet) | Oct – Dec 2024 |

---

## 🎓 Education

- **B.E. CSE (AI & ML)**, A. P. Shah Institute of Technology, Thane · 2024 – 2027 · CGPA 8.24
- **Diploma in Information Technology**, Vidyalankar Polytechnic, Mumbai · 2021 – 2024 · 86.80%

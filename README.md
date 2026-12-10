
# Prediction Portal — Full Stack Machine Learning

### Python | Django REST Framework | React | LSTM

Prediction Portal is an independent educational software project that combines full-stack web development, machine learning, financial data analysis and predictive modeling.

The project explores how machine learning models can be incorporated into web applications through backend APIs, data processing workflows and interactive user interfaces.

**Role:** Software Developer  
**Development period:** 2025  
**Project type:** Independent learning and experimentation  
**Project status:** Experimental prototype  
**Source code:** Private

---

## Project Background

The project originated from my professional experience at SLEP Puerto Cordillera, Chile, where I explored software development using Python, Django REST Framework, React and machine learning.

After the original institutional initiative was discontinued, I continued exploring these technologies independently for educational purposes.

I complemented my professional experience with specialized training and developed a personal stock price prediction project to strengthen my understanding of full-stack machine learning applications.

Prediction Portal is an independent educational project and is not an official SLEP application.

## Learning Objectives

- Develop backend applications using Python and Django REST Framework.
- Build interactive frontend applications with React.
- Explore machine learning models for financial time series.
- Understand LSTM neural network architectures.
- Work with serialized machine learning models.
- Process and visualize datasets.
- Explore the integration of predictive models into web applications.
- Implement authentication and protected application routes.

---

## Technology Stack

### Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Django REST](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)

### Machine Learning & Data Analysis

![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![LSTM](https://img.shields.io/badge/LSTM-Neural_Network-475569?style=flat-square)

---

## Application Components

### Backend

- Django application structure.
- REST API development.
- Account management components.
- Models and serializers.
- API routing and application logic.
- Machine learning model resources.
- Automated testing configuration.

### Frontend

- React application built with Vite.
- Login and registration components.
- Authentication context.
- Public and protected routes.
- Dashboard interface.
- HTTP client configuration using Axios.

### Machine Learning

The project explores Long Short-Term Memory (LSTM) neural networks for financial time-series prediction.

The repository contains:

- LSTM experimentation notebooks.
- Serialized Keras model artifacts.
- Data scaling resources.
- Financial datasets used for experimentation.
- Model conversion and compatibility utilities.
- Example prediction visualizations.

### Data Analysis

Jupyter notebooks were used to explore fundamental data science tools and workflows, including:

- NumPy for numerical computing.
- Pandas for data manipulation.
- Matplotlib for visualization.
- Financial time-series exploration.

---

## Conceptual Architecture

```mermaid
flowchart TD
    A[User] --> B[React Web Application]
    B -->|REST API| C[Django REST Framework]

    C --> D[Account Management]
    C --> E[Application Logic]

    E -.-> F[LSTM Model Artifacts]
    E -.-> G[Data Processing Resources]

    H[Jupyter Notebooks] --> F
    H --> G

    classDef frontend fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef backend fill:#176345,color:#fff,stroke:#124b35
    classDef ml fill:#475569,color:#fff,stroke:#334155

    class B frontend
    class C,D,E backend
    class F,G,H ml
```

This diagram describes the project's conceptual structure based on its application components and machine learning resources. Dashed connections represent intended integration areas that require further runtime validation.

---

## Machine Learning Approach

The project investigates the use of LSTM recurrent neural networks for modeling sequential financial data.

The experimentation includes areas such as:

- Historical stock price analysis.
- Data preparation and scaling.
- Time-series modeling.
- Model serialization.
- Prediction visualization.
- Integration of machine learning resources into web applications.

The project is educational and does not claim validated financial forecasting accuracy, production readiness or commercial investment performance.

## Engineering Challenges

### Full Stack Integration

Exploring the connection between a React frontend and a Django REST Framework backend.

### Machine Learning Integration

Working with trained model artifacts and investigating how predictive capabilities can be incorporated into application workflows.

### Data Processing

Understanding data preparation, transformation and scaling requirements for machine learning applications.

### Authentication

Working with authentication components and protected frontend routes.

### Model Compatibility

Exploring model serialization formats and conversion utilities to support compatibility between machine learning environments.

---

## Complementary Training

### Full Stack Machine Learning | Django REST Framework, React

**Instructor:** Rathan Kumar  
**Platform:** Udemy  
**Completed:** October 19, 2025  
**Duration:** 18.5 hours

[View Certificate of Completion](https://ude.my/UC-c66c15a0-1bc5-4bfb-baf2-ae24f8d43ad3)

This course provided complementary training in full-stack machine learning development and supported my independent experimentation with Python, Django REST Framework and React.

The course and its instructor are acknowledged as educational references. This showcase does not redistribute course materials or third-party source code.

---

## Skills Developed

- Python backend development.
- Django REST Framework.
- React application development.
- REST API integration.
- Machine learning fundamentals.
- LSTM neural networks.
- Financial time-series analysis.
- Data preparation and visualization.
- Model serialization.
- Independent learning and technical experimentation.

## Current Status

Prediction Portal is an educational and experimental software prototype.

The original development history has been preserved in a private repository.

Further work may include dependency validation, model evaluation, reproducibility improvements and selected technical demonstrations.

No production deployment or verified model performance is claimed.

---

## About This Repository

This repository is a public technical case study created for professional portfolio purposes.

It documents the project's educational background, technology stack, application structure and engineering objectives.

The original source code, model artifacts, datasets and configuration files are maintained privately.

## Disclaimer

Prediction Portal is intended for educational and technical experimentation only.

Its predictive models and results should not be interpreted as financial advice or used as a validated investment decision-making system.

---

## Author

**Mauricio Espinosa**

Software Engineer | Python & Full Stack Developer

- [GitHub Profile](https://github.com/mauricioespinosafl)
- [GitLab Profile](https://gitlab.com/mauricioespinosafl)

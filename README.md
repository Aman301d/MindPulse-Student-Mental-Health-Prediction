# 🧠 MINDPULSE

## STUDENT MENTAL HEALTH SCORE PREDICTION

### Understanding the relationship between digital habits, lifestyle patterns, and student well-being --- through machine learning.

```{=html}
<p align="center">
```
`<strong>`{=html}DATA → MACHINE LEARNING → PREDICTION →
INSIGHT`</strong>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<em>`{=html}An end-to-end machine learning application that uses
student lifestyle and social-media usage information to generate a
predicted mental-health score.`</em>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.9.0-orange?logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![Pandas](https://img.shields.io/badge/Data-Pandas-150458?logo=pandas&logoColor=white)
![HTML](https://img.shields.io/badge/Frontend-HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/Styling-CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Logic-JavaScript-F7DF1E?logo=javascript&logoColor=black)

```{=html}
</p>
```

------------------------------------------------------------------------

## ✨ Overview

Student well-being is influenced by many interconnected aspects of
everyday life. Academic demands, sleep, physical activity, social-media
habits, and digital routines can all form part of a broader picture of
student life.

**MINDPULSE** is a machine-learning project built to explore this topic
through data.

The application takes structured information about a student's lifestyle
and digital habits, sends it to a Python backend, and uses a trained
Scikit-learn model to produce a predicted mental-health score.

The project brings together:

-   A trained machine-learning pipeline.
-   A browser-based frontend built with HTML, CSS, and JavaScript.
-   A FastAPI backend that exposes a prediction endpoint.
-   A structured dataset containing student social-media and lifestyle
    information.
-   A simple local workflow that connects the interface to the model.

The goal is to demonstrate how a machine-learning model can be
developed, saved, integrated into an API, and used by a frontend
application.

> **Important:** This project is an educational machine-learning
> demonstration. Its output is a model-generated estimate based on the
> supplied dataset and input fields. It is not a clinical assessment,
> medical diagnosis, or substitute for professional support.

------------------------------------------------------------------------

## 🎯 The Core Idea

**Turn student lifestyle and digital-habit data into a machine-learning
prediction through a usable web application.**

Rather than stopping at model training inside a notebook, this project
takes the next step: packaging the trained pipeline and making it
accessible through a frontend and API.

------------------------------------------------------------------------

## 🖥️ Application Showcase

The screenshots below are intended to document the application
experience. Add your actual screenshots to the `screenshots/` folder
using the filenames shown here.

### 01. Application Homepage

The main interface where users can enter the student information
required by the prediction model.

![Application Homepage](screenshots/homepage.png)

### 02. Prediction Result

The result screen showing the score returned by the machine-learning
backend.

![Prediction Result](screenshots/prediction-result.png)

### 03. API Documentation and Test

The FastAPI Swagger interface, where the prediction endpoint can be
inspected and tested.

![FastAPI API Test](screenshots/api-test.png)

------------------------------------------------------------------------

## 🚀 What Can MINDPULSE Do?

### 1. Collect Student Lifestyle Information

The frontend collects the input attributes used by the model, including:

-   Age
-   Gender
-   Country
-   Academic level
-   Most-used social-media platform
-   Purpose of social-media use
-   Average daily usage hours
-   Daily device unlocks
-   Study hours
-   Physical activity hours
-   Sleep hours per night
-   Stress level

### 2. Process Inputs Through a Backend API

The frontend sends the submitted information to the FastAPI backend as a
structured request.

The backend:

-   Receives the prediction request.
-   Validates the submitted fields with Pydantic.
-   Organizes the input into a Pandas DataFrame.
-   Passes the data to the saved machine-learning pipeline.
-   Returns the model prediction as an API response.

### 3. Generate a Machine-Learning Prediction

The trained Scikit-learn pipeline processes the input and generates a
predicted score.

The model is loaded from `Mental_Health_Model.pkl`, allowing the
application to use the trained pipeline without retraining it every time
the server starts.

### 4. Present the Result in a Web Interface

The JavaScript frontend communicates with the backend and displays the
returned prediction to the user.

### 5. Explore and Test the API

FastAPI automatically provides interactive API documentation, making it
possible to inspect and test the prediction endpoint through a browser.

------------------------------------------------------------------------

## 🏗️ System Architecture

MINDPULSE follows a simple frontend--backend--model architecture.

``` mermaid
flowchart TD
    A["User"] --> B["HTML / CSS / JavaScript Frontend"]
    B -->|"HTTP POST /predict"| C["FastAPI Backend"]
    C --> D["Pydantic Input Validation"]
    D --> E["Pandas DataFrame"]
    E --> F["Saved Scikit-learn Pipeline"]
    F --> G["Predicted Score"]
    G --> H["JSON API Response"]
    H --> B
    B --> I["Prediction Display"]
```

### Architecture Layers

  -----------------------------------------------------------------------
  Layer                               Responsibility
  ----------------------------------- -----------------------------------
  Presentation layer                  Collects user input and displays
                                      the result

  Frontend logic                      Sends requests to the backend and
                                      handles responses

  API layer                           Receives requests and exposes the
                                      prediction endpoint

  Validation layer                    Validates the incoming data using
                                      Pydantic

  Data preparation                    Structures the input using Pandas

  Machine-learning layer              Generates a prediction using the
                                      saved pipeline
  -----------------------------------------------------------------------

### Request Lifecycle

When a user requests a prediction:

1.  The user enters the required information in the browser.
2.  JavaScript collects the submitted values.
3.  The frontend sends an HTTP POST request to `/predict`.
4.  FastAPI receives the request.
5.  Pydantic validates the request fields.
6.  The backend creates a Pandas DataFrame in the feature format
    expected by the model.
7.  The saved Scikit-learn pipeline processes the input.
8.  The model generates a predicted score.
9.  FastAPI returns the prediction as JSON.
10. The frontend displays the returned result.

------------------------------------------------------------------------

## 🧠 Machine Learning Workflow

The machine-learning component was developed in the Jupyter notebook:

`Mental_Health_Model.ipynb`

The trained model is saved as:

`Mental_Health_Model.pkl`

### Model Integration

The project uses a Scikit-learn Pipeline and a Random Forest model. The
pipeline is serialized with Joblib and loaded by the FastAPI
application.

This separates model development from application execution:

-   **Notebook:** model development and training.
-   **Serialized pipeline:** stores the trained preprocessing and
    prediction workflow.
-   **FastAPI:** loads the saved model and exposes predictions.
-   **Frontend:** provides a user-facing way to submit input and view
    output.

### Prediction Flow

``` mermaid
flowchart LR
    A["Student Input"] --> B["Input Validation"]
    B --> C["DataFrame Preparation"]
    C --> D["Trained ML Pipeline"]
    D --> E["Predicted Score"]
    E --> F["Frontend Result"]
```

### Why Save the Pipeline?

Saving the complete pipeline helps keep the preprocessing and prediction
steps together. The application can load the saved object and use the
same fitted workflow during inference.

**Reproducibility note:** The supplied `requirements.txt` pins the
package versions used in the current working environment. Keeping the
model and its compatible Scikit-learn version together is important when
loading serialized models.

------------------------------------------------------------------------

## 🧩 Technology Stack

  Technology         Role
  ------------------ ---------------------------------------------------
  Python             Core programming language
  Scikit-learn       Machine-learning pipeline and Random Forest model
  Pandas             Structuring prediction inputs
  NumPy              Numerical computing dependency
  Joblib             Saving and loading the trained model
  FastAPI            Backend API and request handling
  Pydantic           Request-data validation
  Uvicorn            ASGI server for running FastAPI
  HTML5              Frontend structure
  CSS3               Frontend styling
  JavaScript         Form handling and API communication
  Jupyter Notebook   Model development and experimentation

------------------------------------------------------------------------

## 📊 Dataset

The project uses the dataset:

`Student Social Media And Mental Health Impact.csv`

The dataset provides the student-related information used during model
development.

The application works with features such as demographic information,
academic context, social-media usage, study habits, physical activity,
sleep, and stress level.

### Dataset and Responsible Use

-   Check the dataset's original source and licence before
    redistributing it.
-   Do not publish private, confidential, or personally identifiable
    records.
-   Do not assume that patterns in a dataset establish cause and effect.
-   Predictions reflect the data and modelling choices used during
    training.

If the dataset cannot legally be redistributed, omit the CSV from the
repository and provide an appropriate source and access instructions
only where permitted.

------------------------------------------------------------------------

## 📁 Project Structure

``` text
Mental-Health-Score-Prediction/
│
├── main.py
│   └── FastAPI backend and prediction endpoint
│
├── index.html
│   └── Main web application interface
│
├── style.css
│   └── Frontend styling
│
├── script.js
│   └── Form handling and backend API communication
│
├── Mental_Health_Model.pkl
│   └── Trained Scikit-learn pipeline
│
├── Mental_Health_Model.ipynb
│   └── Model development and training notebook
│
├── requirements.txt
│   └── Python dependencies with pinned versions
│
├── Student Social Media And Mental Health Impact.csv
│   └── Dataset (include only when redistribution is permitted)
│
├── ML Project.html
│   └── Optional exported project document
│
├── screenshots/
│   ├── homepage.png
│   ├── prediction-result.png
│   └── api-test.png
│
├── .gitignore
│   └── Files and folders excluded from version control
│
└── README.md
    └── Project documentation
```

------------------------------------------------------------------------

## 🔌 Backend API

The backend is powered by FastAPI.

### Available Endpoints

  -----------------------------------------------------------------------
  Method                  Endpoint                Purpose
  ----------------------- ----------------------- -----------------------
  GET                     `/`                     Root endpoint

  POST                    `/predict`              Accepts student
                                                  information and returns
                                                  a model prediction
  -----------------------------------------------------------------------

### Prediction Endpoint

**POST** `/predict`

The endpoint accepts structured student information and returns the
prediction generated by the saved machine-learning pipeline.

### Interactive API Documentation

After starting the backend, open:

<http://127.0.0.1:8000/docs>

FastAPI's Swagger UI lets you inspect the endpoint, view its request
schema, submit test data, and inspect the JSON response.

------------------------------------------------------------------------

## ⚙️ Installation and Setup

Follow these instructions to run the project locally on your computer.

### Prerequisites

-   Python installed.
-   VS Code or another code editor.
-   A web browser.
-   The project files downloaded or cloned from the repository.

### 1. Get the Project

Download the repository as a ZIP file from GitHub and extract it.

Open the extracted project folder in VS Code.

Alternatively, clone the repository:

``` bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Mental-Health-Score-Prediction
```

### 2. Install Dependencies

Open a terminal in the project directory and run:

``` bash
python -m pip install -r requirements.txt
```

### 3. Start the FastAPI Backend

In the first terminal, run:

``` bash
python -m uvicorn main:app --reload
```

The backend should be available at:

``` text
http://127.0.0.1:8000
```

Open the API documentation at:

``` text
http://127.0.0.1:8000/docs
```

### 4. Start the Frontend

Open a **second terminal** in the same project directory and run:

``` bash
python -m http.server 5500
```

### 5. Open the Application

Visit:

``` text
http://127.0.0.1:5500/index.html
```

Keep both terminal processes running while using the application.

### 6. Make a Prediction

1.  Open the application in your browser.
2.  Enter the requested student information.
3.  Submit the form.
4.  The frontend sends the data to the FastAPI backend.
5.  The backend runs the saved model.
6.  The predicted score is returned and displayed in the application.

------------------------------------------------------------------------

## 📦 Python Dependencies

The project's `requirements.txt` pins the package versions used in the
working environment:

``` text
fastapi==0.168.0
uvicorn==0.40.0
pydantic==2.13.4
joblib==1.5.3
pandas==3.0.3
scikit-learn==1.9.0
numpy==2.4.6
```

Install them with:

``` bash
python -m pip install -r requirements.txt
```

These versions are recorded for reproducibility. The serialized model
should be loaded with a compatible environment; changing Scikit-learn
versions can cause compatibility problems.

------------------------------------------------------------------------

## 🧪 Example API Request

The following is an illustrative request shape. Use the exact field
names and allowed categorical values shown by the live `/docs` schema in
your running application.

``` json
{
  "age": 21,
  "gender": "Female",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4,
  "daily_unlocks": 80,
  "study_hours": 3,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": 6
}
```

The values above are examples only. The API schema and model's expected
categories are the source of truth for valid inputs.

------------------------------------------------------------------------

## 🔐 Security, Privacy, and Responsible Use

This project is intended for local educational and portfolio
demonstration.

-   Do not commit API keys, passwords, or private credentials.
-   Do not publish personal or confidential student information.
-   Check the dataset's licence before making it publicly available.
-   Treat model predictions as estimates, not facts about an individual.
-   Do not use this project to diagnose, label, rank, or make
    consequential decisions about students.
-   A model trained on historical data can reflect limitations or biases
    in that data.
-   Review and validate predictions before drawing conclusions.

The project is not a medical device and does not provide mental-health
diagnosis or treatment.

------------------------------------------------------------------------

## ⚖️ Current Scope and Limitations

MINDPULSE demonstrates an end-to-end local machine-learning application.
It should not be interpreted as a clinically validated or
production-ready mental-health system.

Current considerations:

-   The output is a prediction from a model trained on the available
    dataset.
-   The prediction depends on the quality, coverage, and limitations of
    the training data.
-   The model may not generalize to populations or situations that are
    not represented in the dataset.
-   A predicted score cannot capture the full complexity of a person's
    mental health.
-   The application is configured for local use; the frontend expects
    the backend at `http://127.0.0.1:8000`.
-   The model artifact and its package versions need to remain
    compatible.
-   No clinical validity, diagnostic accuracy, or real-world outcome
    claim is made by this project.

------------------------------------------------------------------------

## 🛣️ Future Enhancements

Potential directions for extending the project include:

-   Automated model evaluation reports with clearly documented metrics.
-   Cross-validation and more extensive model comparison.
-   Feature-importance and model-explainability views.
-   Improved input validation and clearer error messages.
-   Automated tests for API endpoints and frontend behaviour.
-   A more detailed prediction explanation interface.
-   Better accessibility and responsive design.
-   Model and dataset version tracking.
-   More robust privacy and security controls.
-   Evaluation across different student populations, with appropriate
    safeguards.
-   Deployment only after security, privacy, fairness, and validity
    reviews.

------------------------------------------------------------------------

## 🎓 Engineering Concepts Demonstrated

This project brings together practical concepts from machine learning
and full-stack development:

-   Supervised machine learning.
-   Random Forest modelling.
-   Scikit-learn Pipelines.
-   Model serialization with Joblib.
-   Data handling with Pandas and NumPy.
-   Notebook-based experimentation.
-   REST API development.
-   FastAPI request handling.
-   Pydantic data validation.
-   Frontend/backend integration.
-   HTTP requests and JSON data exchange.
-   Local application development.
-   Dependency pinning and model-version compatibility.
-   Responsible interpretation of machine-learning predictions.

------------------------------------------------------------------------

## 👨‍💻 About the Project

MINDPULSE is an end-to-end student lifestyle and mental-health-score
prediction project built to explore the practical integration of machine
learning into a web application.

It connects a trained Scikit-learn pipeline to a FastAPI backend and a
browser-based frontend, creating a complete workflow from user input to
model-generated output.

The project demonstrates more than model training: it showcases how to
package a model, expose it through an API, connect it to a user
interface, and document the resulting application.

### The Goal

**Make a machine-learning workflow accessible through a simple web
application --- while treating its predictions responsibly.**

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}🧠 MINDPULSE`</strong>`{=html}`<br>`{=html}
`<em>`{=html}From student data to machine-learning
predictions.`</em>`{=html}`<br>`{=html}`<br>`{=html} Built with Python ·
Scikit-learn · FastAPI · Pandas · HTML · CSS · JavaScript
```{=html}
</p>
```

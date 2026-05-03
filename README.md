# Laptop Price Predictor

A machine learning web application that predicts the estimated price of a laptop based on hardware and product features such as RAM, weight, company, laptop type, operating system, CPU, GPU, touchscreen availability, and IPS display availability.

## About the Project

Laptop Price Predictor is a Flask-based machine learning project. The system takes laptop specifications as input and predicts an estimated laptop price in Sri Lankan Rupees (LKR).

This project is useful for learning how machine learning models can be integrated with a web application using Python and Flask.

## Features

* Predicts laptop price based on user input
* Simple and user-friendly web interface
* Supports multiple laptop brands and hardware categories
* Uses a trained machine learning model stored as a pickle file
* Displays the predicted price in LKR
* Built using Flask, HTML, CSS, and Python

## Input Fields

The application uses the following input features:

* RAM size
* Laptop weight
* Company/brand
* Laptop type
* Operating system
* CPU type
* GPU type
* Touchscreen availability
* IPS display availability

## Technologies Used

* Python
* Flask
* NumPy
* Scikit-learn
* HTML
* CSS
* Pickle

## Project Structure

```text
Laptop-Price-Predictor/
│
├── app.py
├── model\_building.ipynb
├── requirements.txt
├── README.md
│
├── model/
│   └── predictor.pickle
│
├── templates/
│   └── index.html
│
├── static/
│   └── css/
│       └── style.css
│
└── assets/
    └── screenshot.png
```

## How to Run the Project Locally

### 1\. Clone the Repository

```bash
git clone https://github.com/your-username/Laptop-Price-Predictor.git
cd Laptop-Price-Predictor
```

### 2\. Create a Virtual Environment

```bash
python -m venv env
```

### 3\. Activate the Virtual Environment

For Windows:

```bash
env\\Scripts\\activate
```

For Git Bash:

```bash
source env/Scripts/activate
```

### 4\. Install Required Packages

```bash
pip install -r requirements.txt
```

### 5\. Run the Flask Application

```bash
python app.py
```

### 6\. Open the Application in Browser

```text
http://127.0.0.1:5000/
```

## Model Information

The machine learning model was trained using laptop specification data. The trained model is saved as:

```text
model/predictor.pickle
```

The Flask application loads this model and predicts the laptop price based on the selected input features.

## Supported Categories

### Company

* Acer
* Apple
* Asus
* Dell
* HP
* Lenovo
* MSI
* Other
* Toshiba

### Laptop Type

* 2 in 1 Convertible
* Gaming
* Netbook
* Notebook
* Ultrabook
* Workstation

### Operating System

* Linux
* Mac
* Other
* Windows

### CPU

* AMD
* Intel Core i3
* Intel Core i5
* Intel Core i7
* Other

### GPU

* AMD
* Intel
* NVIDIA

## Example Output

After entering laptop details, the application displays an estimated laptop price like:

```text
Estimated Price : LKR 213576.61
```

## Purpose of the Project

The main purpose of this project is to demonstrate how a machine learning model can be connected with a web interface to create a real-world prediction system.

This project helped improve skills in:

* Data preprocessing
* Machine learning model training
* Flask web development
* Frontend form handling
* Model integration with a web application

## Future Improvements

* Improve model accuracy using a larger dataset
* Add more laptop features such as screen size, storage type, and processor generation
* Add better validation for user inputs
* Improve the UI design
* Add price comparison charts


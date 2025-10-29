# Resume Analyzer

## Overview
Resume Analyzer is a full-stack application designed to streamline the recruitment process by analyzing resumes and job descriptions. It provides insights into candidate suitability based on predefined criteria, offering a user-friendly interface for recruiters and job seekers.

## Features
- **User Authentication**: Secure login and registration using JWT-based authentication.
- **Resume Upload**: Upload resumes and job descriptions in PDF format.
- **Analysis Results**:
  - Style scores for formatting and grammar.
  - Role recommendations based on a configurable threshold.
- **Search by ID**: Retrieve analysis results using a unique file ID.

## Technologies Used
### Backend
- **Framework**: FastAPI
- **Database**: MongoDB
- **Authentication**: JWT, bcrypt for password hashing
- **Server**: Uvicorn

### Frontend
- **Framework**: Streamlit
- **Styling**: HTML/CSS for custom components

### Tools and Libraries
- Pydantic
- Requests
- PDF parsing libraries

## Installation
### Prerequisites
- Python 3.8+
- MongoDB installed and running

### Steps
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Resume_Analyzer
   ```
2. Install dependencies for the backend:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```
3. Install dependencies for the frontend:
   ```bash
   cd ../frontend
   pip install -r requirements.txt
   ```
4. Start the MongoDB server.
5. Run the backend server:
   ```bash
   cd backend
   uvicorn main:app --reload
   ```
6. Run the frontend application:
   ```bash
   cd ../frontend
   streamlit run app.py
   ```

## Usage
1. Open the frontend application in your browser (Streamlit will provide a local URL).
2. Register or log in to your account.
3. Upload a resume and job description for analysis.
4. View the analysis results, including style scores and role recommendations.
5. Use the "Search by ID" feature to retrieve analysis results for a specific file.

## Project Structure
```
Resume_Analyzer/
├── backend/
│   ├── main.py          # Entry point for the backend
│   ├── login.py         # User authentication logic
│   ├── resume_analyzer.py # Resume analysis logic
│   ├── constants.py     # Configuration constants
│   ├── requirements.txt # Backend dependencies
├── frontend/
│   ├── app.py           # Streamlit application
│   ├── requirements.txt # Frontend dependencies
├── README.md            # Project documentation
```

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request.



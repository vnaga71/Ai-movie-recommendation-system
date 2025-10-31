# AI Powered Movie Recommendation System

## Overview
This project presents a hybrid AI-powered movie recommendation system designed to help users overcome decision fatigue on digital streaming platforms with vast content libraries. Traditional filtering methods do not provide true personalization or help users discover new relevant content. This system combines collaborative filtering (SVD) and content-based filtering (TF-IDF) to deliver personalized movie suggestions with high accuracy and low RMSE.

## Features
- Hybrid recommendation engine combining collaborative filtering (SVD) and content-based filtering (TF-IDF)
- Personalized movie recommendation feed tailored to individual user preferences
- Secure user login, registration, and profile management
- Movie browsing, searching, and dynamic filtering options
- Explicit movie rating system (1-5 stars)
- Admin panel for monitoring key metrics and retraining models
- Security features including SSL/TLS encryption, password hashing, and session management
- Caching and asynchronous API design for real-time performance
- Modular three-tier architecture for scalability and maintainability

## Technologies Used
- Frontend: React.js (Single Page Application)
- Backend: Python Flask and Django
- Machine Learning: Scikit-learn (TF-IDF), Surprise (SVD), Pandas, NumPy
- Databases: Firebase, MySQL, MongoDB
- Deployment: Docker, CDN
- Version Control: Git
- Security: SSL/TLS, password hashing, session tokens

## Architecture
The system is organized in three tiers:

1. **Presentation Tier (Client)**
   - React.js SPA deployed via CDN
   - Handles user interaction and API communication over HTTPS

2. **Application Logic Tier (Backend)**
   - Flask and Django for business logic and API provisioning
   - Includes load balancing, auto-scaling, API Gateway

3. **Data Management Tier (Database)**
   - Firebase, MySQL, MongoDB for persistent data storage
   - Clustering, replication, and caching for performance and availability

## Installation

1. Clone the repository:
git clone <repository-url>

text
2. Create and activate a Python virtual environment:
python -m venv venv
source venv/bin/activate # On Windows use venv\Scripts\activate

text
3. Install backend dependencies:
pip install -r requirements.txt

text
4. Configure database connections for Firebase, MySQL, and MongoDB in the backend configuration files.
5. Run the ETL pipeline to prepare MovieLens dataset.
6. Train the recommendation models (SVD and TF-IDF).
7. Start the backend server:
python app.py

text
8. Navigate to the frontend directory, install dependencies, and start the React app:
cd frontend
npm install
npm start

text
9. Secure your deployment environment with SSL/TLS certificates.

## Usage
- Register or log in to your account.
- Browse movies or use the search and filters to find titles.
- Rate movies to enhance recommendation accuracy.
- Receive personalized movie recommendations instantly.
- Admin users can view system metrics and retrain models when necessary.

## Challenges Addressed
- Cold-start problem managed by hybrid filtering techniques.
- Real-time recommendations enabled through caching and async API design.
- Scalable architecture supports load balancing and auto-scaling for high availability.

## License
This project is licensed under the MIT License.

---

For more detailed technical documentation and model specifics, refer to the project docs.

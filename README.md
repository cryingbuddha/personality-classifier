# Data Mining for Automated Personality Classification

A Flask-based web application that uses machine learning to classify personality types based on the Big Five personality traits questionnaire. The application uses K-Means clustering to group users into 5 different personality clusters based on their responses.

## Overview

This project implements an automated personality classification system that:
- Presents users with a 50-question personality assessment based on the Big Five model
- Stores user responses in a SQLite database
- Uses a pre-trained K-Means clustering model to classify personality types
- Displays personalized results with visual cluster representations

## Features

- **Interactive Quiz Interface**: 50 personality-based questions covering five major traits
- **Real-time Classification**: Instant personality type prediction using machine learning
- **Data Persistence**: SQLite database to store user responses
- **Visual Results**: Cluster-based personality type visualization
- **Responsive Design**: Clean, user-friendly web interface

## Personality Traits Measured

The application assesses five major personality dimensions:

1. **Extraversion (EXT)**: Social engagement, assertiveness, and positive emotions
2. **Emotional Stability (EST)**: Anxiety, emotional reactivity, and stress tolerance  
3. **Agreeableness (AGR)**: Cooperation, trust, and concern for others
4. **Conscientiousness (CSN)**: Organization, responsibility, and self-discipline
5. **Openness (OPN)**: Creativity, intellectual curiosity, and openness to experience

## Technology Stack

- **Backend**: Flask (Python web framework)
- **Database**: SQLite with SQLAlchemy ORM
- **Machine Learning**: scikit-learn (K-Means clustering)
- **Data Processing**: pandas, numpy
- **Frontend**: HTML, CSS, Bootstrap
- **Model Persistence**: pickle

## Project Structure

```
├── app.py                 # Main Flask application
├── model.py              # Machine learning model training script
├── model.pkl             # Pre-trained K-Means clustering model
├── instance/
│   └── user_inputs.db    # SQLite database file
├── static/
│   ├── cluster0.png      # Personality cluster visualizations
│   ├── cluster1.png
│   ├── cluster2.jpeg
│   ├── cluster3.png
│   ├── cluster4.svg
│   └── logo.png
└── templates/
    ├── index.html        # Base template
    ├── quiz.html         # Personality questionnaire
    └── result.html       # Results display page
```

## Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Required Dependencies
```bash
pip install flask
pip install flask-sqlalchemy
pip install pandas
pip install numpy
pip install scikit-learn
```

### Running the Application

1. **Clone the repository:**
   ```bash
   git clone https://github.com/anubhav-n-mishra/Data-Mining-for-automated-personality-classification.git
   cd Data-Mining-for-automated-personality-classification
   ```

2. **Install dependencies:**
   ```bash
   pip install flask flask-sqlalchemy pandas numpy scikit-learn
   ```

3. **Initialize the database (if needed):**
   - Uncomment lines 124-125 in `app.py` for first-time setup
   - Run the application once, then re-comment those lines

4. **Start the Flask server:**
   ```bash
   python app.py
   ```

5. **Access the application:**
   - Open your browser and navigate to `http://localhost:5000`

## Usage

1. **Take the Quiz**: Answer all 50 personality-related questions using the 5-point scale
2. **Submit Response**: Click submit to process your answers
3. **View Results**: See your personality cluster classification with detailed descriptions
4. **Retake Quiz**: Use the interface to take the quiz multiple times

## Machine Learning Model

### Algorithm: K-Means Clustering
- **Clusters**: 5 personality types
- **Features**: 50 personality trait scores (Big Five dimensions)
- **Preprocessing**: Reverse scoring for negatively keyed items
- **Model Format**: Serialized using pickle

### Data Processing
- Handles missing values through dropna()
- Applies reverse scoring to specific items for consistency
- Uses 20 selected features for optimal clustering performance

## API Endpoints

- `GET /` - Display personality questionnaire
- `POST /` - Process quiz submission and redirect to results
- `GET /latest_data` - Show classification results for most recent submission
- `GET /clear` - Reset database (development use)

## Database Schema

The `Scores` table stores user responses with columns for:
- 50 personality trait scores (EXT1-EXT10, EST1-EST10, AGR1-AGR10, CSN1-CSN10, OPN1-OPN10)
- Auto-incrementing ID field
- All responses stored as integers (1-5 scale)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- Big Five personality model research
- Flask framework documentation
- scikit-learn machine learning library
- Bootstrap for responsive design components
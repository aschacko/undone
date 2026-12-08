Team 4 (Team Undone): Ashok Chacko (achac), Laasyasri Rangu (lrangu2)
INFO 490 MG, Fall 2026, Project 2

Undone is a Django web application that helps subscription businesses understand why customers cancel. Users upload cancellation feedback through CSV files and use AI to automatically classify responses into common cancellation themes.

The application provides an analytics dashboard showing the most common cancellation reasons, monthly trends, and differences across subscription plans. Users can also search feedback, correct AI predictions, manage themes, and export their results.

Project Status: P2-A4 Final Implementation

The core Django application and AI classification feature are implemented and working locally. The application supports an end-to-end workflow from CSV upload to AI-generated themes and dashboard analytics.
Feature	Description
User Accounts	Users can sign up, log in, and manage their own datasets. Each dataset is private to its owner.
CSV Upload	Upload cancellation feedback with validation for file type, encoding, size, and required data.
Column Mapping	Map CSV columns to feedback text, date, subscription plan, and customer group. Preview the first five rows before importing.
Data Import	Store valid feedback responses in SQLite and report skipped rows or unreadable dates.
AI Classification	Automatically classify unassigned feedback into four cancellation themes using TF-IDF and Logistic Regression.
Confidence Scores	Store and display the model's predicted probability for each assigned theme.
Analytics Dashboard	View total responses, theme distributions, monthly cancellation trends, and subscription plan comparisons.
Response Explorer	Search and filter responses by feedback text, theme, and subscription plan.
Theme Management	Create, rename, delete, and manually assign themes. Users can correct AI predictions.
CSV Export	Export customer feedback and assigned themes to a CSV file.
JSON API	Provide dataset summary statistics with authentication and ownership protection.
- Backend: Python 3.11+, Django 5.2 LTS
- Database: SQLite
- Frontend: Django templates, HTML, CSS, Chart.js
- AI/ML: Scikit-learn, TF-IDF, Logistic Regression
- Model Storage: Joblib
- Static Files: WhiteNoise
- Data Processing: Python CSV utilities and Django ORM
```
git clone https://github.com/aschacko/undone.git
cd undone
```
```
python3 -m venv .venv
source .venv/bin/activate
```
For Windows:
```
.venv\Scripts\activate
```
```
pip install -r requirements.txt
```
The requirements include Django, Scikit-learn, Joblib, WhiteNoise, and Python-dotenv.
Copy the example environment file:
```
cp .env.example .env
```
Generate a Django secret key:
```
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```
Add the generated key to .env:
```
SECRET_KEY=your-generated-secret-key
```
Never commit .env or private credentials.
Variable	Required	Description
SECRET_KEY	Yes	Django secret key
ALLOWED_HOSTS	Production	Comma-separated allowed hostnames
DEMO_PASSWORD	Optional	Password used when creating the demo account
```
python manage.py migrate --settings=undone_project.settings.development
```
Optional: Create an account with sample data.
```
python manage.py load_demo --username demo --settings=undone_project.settings.development
```
The command prompts for a password if one was not provided through the environment.

The demo uses sample_data/sample_cancellations.csv, containing 46 synthetic cancellation records. One row has empty feedback and is skipped during import, leaving 45 responses available for analysis.

The sample data is fictional and does not contain real customer information.
```
python manage.py runserver --settings=undone_project.settings.development
```
Open:

http://127.0.0.1:8000/

Log in using the demo account or create a new account.
The main application workflow is:
1. Upload CSV: Upload a file containing customer cancellation feedback.
2. Map Columns: Select the feedback column and any optional date, plan, or customer group columns.
3. Import Responses: Preview the first five rows and import the validated feedback into the database.
4. Analyze with AI: Open the dataset dashboard and click Analyze with AI.
5. View Results: The model classifies unassigned responses and saves predicted themes with confidence scores.
6. Review Feedback: Open the Responses tab to inspect predictions and manually correct any incorrect themes.
7. Explore Dashboard: View theme distributions, monthly trends, and subscription plan statistics.
8. Export Results: Download the categorized feedback as a CSV file.
Undone uses a supervised text classification model built with TF-IDF and Logistic Regression through Scikit-learn.

The model classifies customer cancellation feedback into four themes:
- Pricing
- Product Issues
- Customer Support
- Lack of Use
1. Django retrieves customer feedback from the selected dataset.
2. TF-IDF converts the text into numerical features.
3. Logistic Regression predicts a cancellation theme and probability score.
4. The predicted theme and confidence score are saved to the database.
5. The dashboard and response explorer display the updated results.
The AI model is stored at:

ai_comparison/cancellation_logistic.joblib

The Django integration is implemented in:

feedback/ai_classifier.py

The classifier uses two existing database service functions in feedback/services.py:
```
responses_for_analysis(dataset)
apply_theme_assignments(dataset, assignments)
```
responses_for_analysis() retrieves response IDs and feedback text.

apply_theme_assignments() stores predicted themes and confidence scores. New AI-generated themes are marked as Detected by AI.

The current integration classifies responses without existing theme assignments. Previously assigned themes are preserved so users' manual corrections are not overwritten.
The Logistic Regression model was trained on 92 synthetic cancellation feedback examples and evaluated using 32 synthetic development test responses.
Metric	Result
Initial accuracy	84.4%
Updated accuracy	90.6%
Macro F1 score	0.905
Correct development predictions	29 of 32
Saved model size	44.9 KB
Prediction time	Approximately 0.002 seconds for 32 responses
The model initially misclassified several responses because similar cancellation reasons were written in different ways.

After reviewing the errors and adding more varied training examples, accuracy improved from 84.4% to 90.6% on the same development set.

Evaluation limitation: These results are based on synthetic development data. Because the development examples were also used to guide model improvements, the reported accuracy is not an independent estimate of performance on real customer feedback.
Train and evaluate the model using:
```
python -m ai_comparison.logistic_model
```
The training and evaluation files are:
- sample_data/train.csv
- sample_data/test.csv
The experiment saves the trained model to:

ai_comparison/cancellation_logistic.joblib

Prediction results are saved to:

results/logistic_predictions.csv
The integrated model was tested locally using the synthetic demo dataset.

After selecting Analyze with AI, Undone successfully assigned themes to all 45 imported responses.

The dashboard displayed the following distribution:
Theme	Responses	Percentage
Pricing	17	37.8%
Product Issues	12	26.7%
Customer Support	9	20.0%
Lack of Use	7	15.6%
The Responses page also displayed individual predictions and confidence scores.

Assigning a theme to every response does not mean every prediction was correct. Users can review and manually correct classifications.
Undone uses three primary models:

Dataset
- Represents an uploaded cancellation feedback dataset.
- Belongs to a specific user.
- Tracks its import and analysis status.
FeedbackResponse
- Stores individual cancellation feedback.
- Includes text, date, subscription plan, customer group, theme, and confidence score.
Theme
- Represents a cancellation category within a dataset.
- Distinguishes manually created and AI-generated themes.
```
User
 └── Dataset
      ├── FeedbackResponse
      │    └── Theme (optional)
      └── Theme
```
Deleting a dataset removes its associated feedback. Deleting a theme unassigns related responses without deleting the original customer feedback.

Dataset names are unique per owner, and theme names are unique per dataset.
The application provides a JSON endpoint for dataset summary statistics:
```
/api/datasets/<id>/summary/
```
The API supports the dashboard by returning aggregated feedback data.

Access is protected through Django authentication and dataset ownership checks.

Unauthenticated users receive an authentication error, and users cannot retrieve another user's private dataset.
Run the Django test suite:
```
python manage.py test --settings=undone_project.settings.development
```
The original Django test suite contains 29 tests covering CSV validation, uploads, database behavior, authentication, dataset ownership, theme management, response filtering, the JSON API, CSV export, and the upload-to-dashboard workflow.

AI integration can also be verified through the application by uploading sample feedback, clicking Analyze with AI, and checking the saved predictions.

AI integration tests verify that predicted themes are saved correctly, dataset ownership is enforced, and existing manual theme assignments are preserved.

```
undone/
├── ai_comparison/
│   ├── logistic_model.py
│   ├── common.py
│   └── cancellation_logistic.joblib
├── feedback/
│   ├── ai_classifier.py
│   ├── models.py
│   ├── services.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── tests.py
│   └── templates/
├── undone_project/
│   └── settings/
│       ├── base.py
│       ├── development.py
│       └── production.py
├── sample_data/
│   ├── train.csv
│   ├── test.csv
│   └── sample_cancellations.csv
├── results/
├── docs/
├── manage.py
├── requirements.txt
└── README.md
```
Production mode uses separate Django settings with debugging disabled.

Before deploying, configure a secure SECRET_KEY and ALLOWED_HOSTS.

Collect static files using:
```
python manage.py collectstatic --settings=undone_project.settings.production
```
Check deployment configuration using:
```
python manage.py check --deploy --settings=undone_project.settings.production
```
The application uses WhiteNoise to serve static files. Production deployment also requires appropriate environment configuration, dependency installation, database migrations, and verification of the trained model file.
The core application and AI classification workflow are implemented, but several limitations remain.
- Synthetic training data: The model has not been independently validated on real customer cancellation feedback.
- Limited categories: The current classifier recognizes only four cancellation themes. More categories could improve the usefulness of predictions.
- Low-confidence predictions: Some responses receive uncertain or incorrect classifications. Users can manually correct them.
- Synchronous analysis: AI classification runs during the web request rather than in a background task, which may limit scalability for larger datasets.
- Deployment validation: Production reliability and scalability require additional testing.
Future improvements include expanding the training dataset, adding more cancellation categories, improving confidence handling, and evaluating the model using independently held-out realistic feedback.
- P2-A3 AI Implementation — Model selection, implementation plan, and experimental results.
- Development Roadmap — Project milestones and earlier development plans.
- Team Notes — Development notes and team progress.
- Wireframes — Original application designs.
- Project Idea Description — Original Project 2 proposal.
  
## Documentation

- [P2-A3 AI Implementation](docs/P2-A3_ai_implementation.md)
- [Development Roadmap](docs/P2-A3_roadmap.md)
- [Team Notes](docs/notes/notes.txt)
- [Wireframes](docs/wireframes/)
- [Project Idea Description](docs/Undone_Project_Idea_Description.pdf)

Ashok Chacko
- Developed the Django application architecture and backend functionality.
- Implemented database models, CSV uploading, validation, and column mapping.
- Built the dashboard, user authentication, feedback management, and JSON API.
- Implemented the database service functions used for AI integration.
- Worked on deployment and application documentation.
- Contributed to project planning, development milestones, and the product presentation.
Laasyasri Rangu
- Defined the project scope, target users, core features, and AI implementation plan.
- Developed the AI text classification system using TF-IDF and Logistic Regression with Scikit-learn.
- Prepared and expanded synthetic training and testing datasets for cancellation feedback.
- Evaluated model performance using accuracy, precision, recall, and F1 scores.
- Analyzed incorrect predictions and improved development accuracy from 84.4% to 90.6%.
- Integrated the trained AI model into Django using the existing feedback service functions.
- Implemented automatic theme classification, confidence scoring, and database updates through the AI integration.
- Researched alternative AI approaches and evaluated tradeoffs involving model size, performance, and deployment constraints.
- Documented AI implementation, evaluation results, limitations, and future improvements.
- Contributed to project planning, development milestones, and the product presentation.
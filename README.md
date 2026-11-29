# Verifai --- AI Review Intelligence & Trust Analyzer

> **Fake Review Detector with multi-signal review analysis**

Verifai is a full-stack AI-assisted review intelligence system developed
as a B.Tech CSE (AI) project.

The project started as a conventional fake-review classification system
and was extended into a broader review analysis platform. Instead of
returning only **Fake/Genuine**, Verifai combines the primary ML
authenticity signal with supporting signals such as suspicious writing
patterns, sentiment, duplicate reviews, rating-text consistency,
multi-review analysis, aspect-level insights, and an indicative
reliability score.

The goal is **not to claim that a review is definitely fake**. The
system presents multiple pieces of evidence so that users can make a
more informed judgment.

------------------------------------------------------------------------

## 1. Project Overview

### Problem

Online shopping platforms contain large amounts of user-generated review
content. Some reviews may be misleading, repetitive, overly promotional,
or otherwise suspicious.

A simple binary classifier is useful, but it does not answer important
questions such as:

-   Why does a review look suspicious?
-   Is the wording unusually promotional or repetitive?
-   What is the sentiment of the review?
-   Are multiple reviews exact duplicates?
-   Does the written opinion agree with the supplied star rating?
-   What patterns appear across a group of reviews?
-   What product aspects are being discussed?
-   What is the overall reliability signal from the available evidence?

### Solution

Verifai addresses these questions by combining:

1.  **ML-based Fake/Genuine Detection**
2.  **Suspicious Pattern Detection**
3.  **Sentiment Analysis**
4.  **Exact Duplicate Review Detection**
5.  **Rating vs Text Consistency**
6.  **Product-Level / Multi-Review Analysis**
7.  **Indicative Reliability / Trust Signal**
8.  **Aspect-Level Review Analysis**
9.  **Review-Level Results and Filtering**
10. **Single and Batch Review Analysis**
11. **Review Analysis History**

------------------------------------------------------------------------

# 2. Final Project Identity

  Item                  Details
  --------------------- -----------------------------------------------------
  Project Title         Fake Review Detector
  Application Name      **Verifai**
  Concept               AI Review Intelligence & Trust Analyzer
  Project Type          B.Tech CSE (AI) Major Project
  Backend               Python + Flask
  Machine Learning      Scikit-learn
  Text Representation   TF-IDF
  Primary Classifier    Logistic Regression
  Frontend              React + TypeScript
  Styling               CSS / Tailwind-based UI components where applicable
  API Communication     REST-style Flask endpoints
  Deployment Scope      Local development / academic demonstration

------------------------------------------------------------------------

# 3. What Changed From the Earlier Version

The original system was primarily a **single fake-review prediction
application**.

The project was upgraded to analyze reviews from multiple perspectives
instead of relying on one classification output.

### Major changes

-   Reworked the ML dataset approach to use **fake/genuine labelled
    review data** rather than treating sentiment polarity as review
    authenticity.
-   Improved the training and evaluation pipeline.
-   Retained **TF-IDF + Logistic Regression** as the primary practical
    ML approach.
-   Added explainable suspicious-pattern analysis.
-   Added independent sentiment analysis.
-   Added exact duplicate review detection.
-   Added rating-text consistency analysis using the actual incoming
    rating.
-   Added batch / multi-review analysis.
-   Added product-level aggregation of review evidence.
-   Added aspect-level analysis such as quality, price, delivery,
    packaging and durability.
-   Added indicative reliability/trust scoring.
-   Added review-level result cards.
-   Added filtering between all, genuine and suspicious review results.
-   Added batch analysis history and restoration support.
-   Improved frontend presentation and result visualization.
-   Corrected review-text field mapping so actual review text is visible
    in result cards.
-   Improved the distinction between **ML predictions** and **supporting
    heuristic/contextual signals**.
-   Removed the need to present unavailable or fabricated product-review
    data as real evidence.

------------------------------------------------------------------------

# 4. Final System Architecture

``` text
                    USER
                     │
                     ▼
              React + TypeScript UI
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
 Single Review              Multiple Reviews
        │                         │
        └────────────┬────────────┘
                     ▼
                Flask API
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
   ML Authenticity       Review Intelligence
      Pipeline                 Pipeline
          │                     │
          │        ┌────────────┼────────────┐
          │        │            │            │
          ▼        ▼            ▼            ▼
      TF-IDF   Suspicious    Sentiment   Rating/Text
          │      Patterns     Analysis   Consistency
          ▼        │            │            │
   Logistic         └──────┬─────┴────────────┘
   Regression              │
          │                ▼
          └──────► Multi-Review Analysis
                           │
                ┌──────────┼──────────┐
                ▼          ▼          ▼
             Duplicate   Aspects   Review-Level
             Detection   Analysis   Results
                │          │          │
                └──────────┴──────────┘
                           │
                           ▼
                Indicative Reliability
                           │
                           ▼
                    React Result UI
```

### Important architectural distinction

Verifai contains two complementary layers:

**A. Authenticity prediction**

The trained ML pipeline provides the primary fake/genuine authenticity
signal.

**B. Review intelligence**

Additional analysis provides context such as suspicious patterns,
sentiment, rating consistency, duplicate patterns, aspect information
and product-level review behavior.

These supporting signals must not be described as equivalent to the
trained classifier.

------------------------------------------------------------------------

# 5. Machine Learning Pipeline

The final ML pipeline follows this general flow:

``` text
Review Dataset
      ↓
Data Cleaning
      ↓
Text Preprocessing
      ↓
Train/Test Split
      ↓
TF-IDF Feature Extraction
      ↓
Model Experiments
      ↓
5-Fold Cross Validation
      ↓
Model Selection / Tuning
      ↓
Logistic Regression
      ↓
Evaluation
      ↓
Saved Model + Vectorizer + Metadata
      ↓
Flask Prediction API
```

## Text preprocessing

The preprocessing pipeline includes operations such as:

-   lowercasing
-   HTML removal
-   URL removal
-   contraction handling
-   duplicate removal
-   minimum/maximum review length validation
-   text normalization

## Model selection

Models and vectorizer configurations are compared during training rather
than assuming that one algorithm is automatically best.

The final documented production model uses:

-   **TF-IDF**
-   **Logistic Regression**
-   optimized text representation
-   cross-validation during model selection

------------------------------------------------------------------------

# 6. Dataset and Model Evaluation

The earlier project used an Amazon Polarity dataset. A major
methodological correction was made because **sentiment polarity is not
the same thing as fake/genuine authenticity**.

The upgraded system uses a dataset containing explicit fake/genuine
labels.

### Final cleaned dataset

``` text
Total reviews: 28,530

Genuine: 14,162
Fake:    14,368
```

### Label mapping

``` text
0 = Genuine
1 = Fake
```

### Train/Test

``` text
Training reviews: 22,824
Testing reviews:   5,706
```

### Latest documented reference metrics

``` text
Model:        Logistic Regression
Vectorizer:   Optimized TF-IDF
Cross-validation: 5-fold weighted F1

Accuracy:     72.59%
Precision:    72.59%
Recall:       72.59%
F1 Score:     72.59%
ROC-AUC:      80.59%
```

Additional documented metrics:

``` text
Sensitivity: 73.45%
Specificity: 71.72%
```

### Interpretation

These results describe performance on the evaluated dataset.

They should **not** be interpreted as proof that Verifai can correctly
identify every fake review on real-world e-commerce platforms.

------------------------------------------------------------------------

# 7. Feature 1 --- Fake/Genuine Review Detection

This is the primary ML feature.

The system accepts review text, transforms it using the trained TF-IDF
vectorizer, and sends the resulting representation to the Logistic
Regression classifier.

The result includes an authenticity classification and
confidence-related information.

### Purpose

``` text
Input review
      ↓
ML model
      ↓
Fake / Genuine signal
```

This is the foundation of the system.

------------------------------------------------------------------------

# 8. Feature 2 --- Suspicious Pattern Detection

A binary prediction alone does not explain why a review may deserve
attention.

Verifai therefore extracts understandable textual and structural
signals.

Examples include:

-   excessive praise
-   repetitive phrases
-   promotional language
-   urgency or pressure language
-   unusually specific wording
-   review length
-   word count
-   sentence count
-   average word length
-   exclamation/question frequency
-   capitalization ratio
-   positive/negative word counts
-   repetition ratio
-   unique-word ratio
-   known suspicious indicator phrases

### Important limitation

These signals are **supporting evidence**, not proof of fraud.

A review containing many suspicious patterns may still be genuine.

------------------------------------------------------------------------

# 9. Feature 3 --- Sentiment Analysis

Sentiment analysis determines the general opinion expressed by the
review.

Supported categories include:

``` text
Positive
Negative
Neutral
```

Sentiment is intentionally treated separately from authenticity.

For example:

``` text
Genuine + Positive
Genuine + Negative
Fake + Positive
Fake + Negative
```

are all possible combinations.

Therefore:

> **Positive does not mean genuine, and negative does not mean fake.**

Sentiment provides context rather than the final authenticity decision.

------------------------------------------------------------------------

# 10. Feature 4 --- Exact Duplicate Review Detection

Verifai checks a review set for exact repeated review text after
normalization.

Example:

``` text
3 reviews
2 unique reviews
1 duplicate review
```

### Why this matters

Repeated review text can reduce the diversity of the review set and may
indicate repeated or copied content.

However:

> Exact duplication alone does not prove coordinated fraud.

The locked scope is **exact duplicate detection**, not advanced
attribution of coordinated fraud networks.

------------------------------------------------------------------------

# 11. Feature 5 --- Rating vs Text Consistency

A review can contain both:

-   a written opinion
-   a star rating

Verifai compares these two pieces of information.

Example:

``` text
Written text: strongly positive
Rating:       1/5
```

This is a strong mismatch and therefore becomes a supporting warning
signal.

### Important implementation improvement

The backend was changed to use the **actual incoming rating** rather
than relying on a hardcoded/default rating.

The rating is passed into the review analyzer, which calculates
consistency and returns the result through the API.

The frontend then displays the returned `consistency_percentage`.

### Verified flow

``` text
Frontend Rating
      ↓
Flask Request
      ↓
Review Analyzer
      ↓
Consistency Calculation
      ↓
JSON Response
      ↓
React Result Card
```

### Example verification

``` text
Positive review
Rating: 1/5

Rating Consistency: 0%
```

Rating inconsistency is an indicator, not proof of manipulation.

------------------------------------------------------------------------

# 12. Feature 6 --- Product-Level / Multi-Review Analysis

The project was extended from analyzing one review to analyzing a
**group of reviews together**.

``` text
Single Review
      ↓
Individual evidence

Multiple Reviews
      ↓
Patterns across the review set
      ↓
Product-level evidence
```

### Batch pipeline

``` text
User enters multiple reviews
          ↓
React batch analysis
          ↓
Flask /batch-predict
          ↓
Individual review analysis
          ↓
Aggregate review-set analysis
          ↓
Duplicates + Sentiment + Suspiciousness + Aspects
          ↓
Indicative Reliability Signal
          ↓
Product-level UI
```

### Product-level view can show

-   number of reviews analyzed
-   genuine indicators
-   suspicious indicators
-   authenticity distribution
-   sentiment distribution
-   duplicate count
-   duplicate summary
-   rating/text consistency where applicable
-   aspect analysis
-   review-level results
-   review filters
-   indicative reliability score

------------------------------------------------------------------------

# 13. Feature 7 --- Aspect-Level Analysis

The system analyzes what users are actually discussing about the
product.

Supported aspects include areas such as:

-   Quality
-   Price
-   Delivery
-   Packaging
-   Durability
-   Other supported product themes

For detected aspects, the system can provide information such as:

-   aspect name
-   mention count
-   dominant sentiment
-   positive percentage
-   neutral percentage
-   negative percentage
-   relevant keywords

### Example

``` text
Quality
├── Mentions: 12
├── Positive: 75%
├── Neutral: 17%
└── Negative: 8%
```

### Why this feature matters

A user does not only want to know whether reviews look suspicious. They
also want to understand **what reviewers are saying about the product**.

Aspect analysis converts raw review text into product-level evidence.

------------------------------------------------------------------------

# 14. Feature 8 --- Indicative Reliability / Trust Signal

Verifai combines available supporting signals into an overall
**indicative reliability/trust signal**.

The score is intended to summarize evidence such as:

-   authenticity predictions
-   suspicious patterns
-   duplicate behavior
-   rating/text consistency
-   review-set characteristics
-   other available review intelligence

### Important interpretation

The score is **not**:

-   a probability that the product is genuine
-   a guarantee that the reviews are real
-   a scientific measurement of product quality

It is an **indicative summary of the analyzed evidence**.

------------------------------------------------------------------------

# 15. Review-Level Results

Aggregate results are useful, but users also need to know which
individual reviews contributed to the result.

The product-level screen therefore contains a **Review-Level Results**
section.

Each review result can show:

-   review number
-   actual review text
-   genuine/suspicious status
-   confidence
-   suspiciousness score

### Filters

``` text
All
Genuine
Suspicious
```

This makes the product-level analysis traceable instead of hiding
everything behind one aggregate number.

------------------------------------------------------------------------

# 16. Review History

The frontend maintains analysis history.

Single-review records and batch-analysis records can be handled
separately.

The history functionality supports:

-   saving analysis results
-   displaying previous analyses
-   selecting previous records
-   restoring the corresponding analysis mode
-   restoring saved batch results
-   clearing history

Browser-side persistence is used where implemented, including local
storage for review history.

------------------------------------------------------------------------

# 17. Frontend Improvements

The UI was substantially redesigned from the earlier basic interface.

### Current design goals

-   clean analytical interface
-   clear result hierarchy
-   readable metrics
-   responsive layout
-   separate single-review and batch-review workflows
-   clear suspicious/genuine states
-   product-level analysis
-   review-level traceability
-   aspect analysis
-   duplicate analysis
-   rating consistency display
-   history access

The interface was intentionally kept focused on the project rather than
turning it into an unrelated dashboard.

------------------------------------------------------------------------

# 18. Backend Improvements

The Flask backend now acts as the integration layer between the frontend
and analysis components.

Responsibilities include:

-   receiving review input
-   validating request data
-   running ML prediction
-   running review intelligence analysis
-   accepting actual rating values
-   calculating rating-text consistency
-   handling batch review requests
-   aggregating review-set results
-   returning structured JSON responses

The backend keeps the ML prediction logic and supporting review-analysis
logic as separate responsibilities.

------------------------------------------------------------------------

# 19. Web Scraping / Product URL Handling

The earlier version included product-review scraping functionality.

The project originally attempted to retrieve reviews from product pages
such as Amazon using multiple scraping strategies.

However, real-world e-commerce scraping is unreliable because websites
may change HTML structures, block automated requests, require
authentication, or introduce anti-bot mechanisms.

Therefore:

> **A failed product scrape must not be presented as real product-review
> evidence.**

The project prioritizes transparent handling of unavailable external
data over fabricating review results.

Where product/review data is not successfully obtained, the system
should clearly communicate the limitation.

------------------------------------------------------------------------

# 20. Project Structure

The implementation is organized around backend, frontend, model, dataset
and utility components.

A representative structure is:

``` text
verifai/
│
├── backend/
│   ├── app.py
│   ├── fake_detector.py
│   ├── predict.py
│   ├── review_analyzer.py
│   ├── web_scraper.py
│   ├── train_model.py
│   ├── utils.py
│   ├── requirements.txt
│   │
│   ├── dataset/
│   │   └── data/
│   │       └── fake_genuine_reviews.csv
│   │
│   └── model/
│       ├── fake_review_model.joblib
│       ├── vectorizer.joblib
│       └── training_metadata.json
│
├── frontend/
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   └── services/
│       └── api.ts
│
├── README.md
└── project documentation
```

Exact paths may vary depending on the packaged/deployed version.

------------------------------------------------------------------------

# 21. Main Technologies

## Backend

-   Python
-   Flask
-   REST API
-   Joblib

## Machine Learning

-   Scikit-learn
-   TF-IDF
-   Logistic Regression
-   Cross-validation
-   Model evaluation

## NLP / Text Analysis

-   text preprocessing
-   sentiment analysis
-   suspicious-pattern analysis
-   duplicate detection
-   aspect extraction
-   rating-text comparison

## Frontend

-   React
-   TypeScript
-   HTML/CSS
-   responsive UI
-   API integration

------------------------------------------------------------------------

# 22. API-Level Concept

The application uses a backend API to connect the frontend with the
analysis pipeline.

Conceptually:

``` text
POST /predict
```

handles single-review analysis.

``` text
POST /batch-predict
```

handles multi-review analysis.

The exact request and response schema should be taken from the current
backend implementation when integrating or modifying the project.

------------------------------------------------------------------------

# 23. Testing and Verification

The project has been tested at both individual-feature and integrated UI
levels.

### Verified areas include

#### Single review

-   review input
-   ML prediction
-   confidence
-   sentiment
-   suspiciousness
-   rating input
-   rating consistency
-   result display

#### Duplicate detection

Example verification:

``` text
3 reviews
2 unique
1 duplicate
```

#### Batch analysis

Example verified batch:

``` text
8 reviews analyzed
6 genuine indicators
2 suspicious indicators
```

#### Review-level results

Verified that:

-   actual review text is displayed
-   genuine/suspicious filtering works
-   review-level results correspond to the analyzed batch

#### Rating consistency

Verified example:

``` text
Positive review
Rating: 1/5
→ Rating Consistency: 0%
```

------------------------------------------------------------------------

# 24. Interpretation Rules

These rules are important for correct project presentation.

### Rule 1

**Fake/Genuine prediction is a model signal.**

It is not perfect truth detection.

### Rule 2

**Suspiciousness is supporting evidence.**

A high suspiciousness score does not prove fraud.

### Rule 3

**Sentiment is independent of authenticity.**

Positive does not mean genuine.

Negative does not mean fake.

### Rule 4

**Rating mismatch is an indicator.**

It deserves attention but does not prove manipulation.

### Rule 5

**Duplicate text is an indicator.**

Repeated text may indicate low review diversity, but does not
automatically prove coordinated fraud.

### Rule 6

**Reliability/trust is indicative.**

The score summarizes available signals. It is not a factual probability.

### Rule 7

**Multiple signals provide stronger context than one signal alone.**

The main value of Verifai is the combination of ML prediction and
explainable review intelligence.

------------------------------------------------------------------------

# 25. Known Limitations

Verifai is an academic project and has several practical limitations.

## Dataset dependence

Model performance depends on the quality, distribution and labeling of
the training dataset.

## Model limitations

The current model should not be presented as a universal detector for
every type of fake review.

## Heuristic limitations

Some supporting signals use rule-based or heuristic logic.

These signals are explainable but are not independently proof of fraud.

## Rating availability

Rating-text consistency requires a meaningful rating.

If no actual rating is available, the system should not present a
fabricated consistency measurement.

## Duplicate detection scope

The implemented feature focuses on exact duplicate review text.

It should not be described as a complete system for detecting
coordinated reviewer networks.

## Web scraping limitations

External e-commerce websites may block requests or change their page
structure.

Therefore scraped results cannot always be guaranteed.

------------------------------------------------------------------------

# 26. What Verifai Does NOT Claim

Verifai does **not** claim to:

-   prove that a person is fraudulent
-   prove that a review is definitely fake
-   determine the objective truth of a product
-   guarantee real-world review authenticity
-   replace human judgment
-   identify coordinated fraud networks with certainty

Preferred wording:

> **"Multiple suspicious signals were detected."**

Avoid:

> "This review is definitely fraudulent."

------------------------------------------------------------------------

# 27. Running the Project

## Backend

Create/activate a Python environment and install the backend
dependencies:

``` bash
pip install -r requirements.txt
```

Start the Flask application using the project's configured startup
method.

Typical development execution:

``` bash
python app.py
```

The API is configured for local development and commonly runs on:

``` text
http://127.0.0.1:5000
```

Check the current `app.py` configuration before changing the port.

------------------------------------------------------------------------

## Frontend

Install Node.js dependencies:

``` bash
npm install
```

Start the frontend using the project's configured development script:

``` bash
npm run dev
```

Use the terminal output to open the generated local frontend URL.

------------------------------------------------------------------------

# 28. Typical User Workflow

## Single Review

``` text
1. Open Verifai
2. Enter/paste a review
3. Provide a rating if available
4. Run analysis
5. View authenticity signal
6. Review confidence
7. Check sentiment
8. Check suspicious patterns
9. Check rating/text consistency
10. Interpret the result together
```

## Batch / Product Review Analysis

``` text
1. Enter multiple reviews
2. Submit batch analysis
3. Review authenticity distribution
4. Check suspicious indicators
5. Check duplicate reviews
6. Check sentiment distribution
7. Review aspect-level insights
8. Inspect individual review cards
9. Filter genuine/suspicious reviews
10. Check indicative reliability signal
```

------------------------------------------------------------------------

# 29. Why the Project Was Expanded

The upgrade was not intended to make the project complicated for
appearance.

The reasoning was straightforward:

``` text
Simple detector
      ↓
Fake/Genuine result
      ↓
Limited explanation
```

was expanded into:

``` text
Review Intelligence
      ↓
Authenticity
+ Suspicious Patterns
+ Sentiment
+ Rating Consistency
+ Duplicate Detection
+ Aspect Analysis
+ Multi-Review Patterns
      ↓
More understandable evidence
```

This makes the system more useful while keeping each major component
explainable.

------------------------------------------------------------------------

# 30. Academic Contribution

The main contribution of the project is **system integration and
explainable review analysis**, rather than inventing a new ML algorithm.

The project demonstrates how:

-   supervised ML can classify review authenticity patterns
-   TF-IDF can represent review text
-   Logistic Regression can provide a practical baseline classifier
-   rule-based signals can provide explainability
-   sentiment can provide independent contextual information
-   duplicate analysis can expose repeated content
-   rating-text comparison can expose inconsistencies
-   multiple reviews can be aggregated into product-level evidence
-   aspect analysis can summarize what reviewers discuss
-   frontend and backend components can be integrated into one usable
    application

------------------------------------------------------------------------

# 31. Future Improvements

Possible future improvements include:

-   larger and more diverse fake/genuine datasets
-   multilingual review support
-   stronger semantic similarity detection
-   reviewer-level behavioral analysis
-   coordinated review detection
-   temporal review-pattern analysis
-   platform-specific model adaptation
-   improved external review acquisition through compliant APIs
-   continuous model evaluation and retraining
-   stronger explainability methods

These are future directions and should not be presented as currently
implemented features.

------------------------------------------------------------------------

# 32. Development Philosophy

The project follows a simple principle:

> **Build useful functionality first, then improve presentation.**

Future changes should:

1.  Inspect the existing implementation.
2.  Modify only the required component.
3.  Preserve working functionality.
4.  Test the change.
5.  Update documentation to match actual behavior.
6.  Avoid adding features merely for appearance.

The source code and verified application behavior remain the primary
source of truth.

------------------------------------------------------------------------

# 33. Final Feature Checklist

``` text
Fake/Genuine Review Detection          ✅
Suspicious Pattern Detection           ✅
Sentiment Analysis                     ✅
Exact Duplicate Detection              ✅
Rating vs Text Consistency             ✅
Product-Level / Multi-Review Analysis  ✅
Aspect-Level Analysis                  ✅
Indicative Reliability Signal          ✅
Review-Level Results                   ✅
Review Filtering                       ✅
Single Review Analysis                 ✅
Batch Review Analysis                  ✅
Review History                         ✅
Frontend/Backend Integration            ✅
```

------------------------------------------------------------------------

# 34. Project Status

``` text
Core feature implementation     COMPLETE
ML pipeline                     IMPLEMENTED
Backend integration              IMPLEMENTED
Frontend integration             IMPLEMENTED
Single-review analysis           IMPLEMENTED
Batch analysis                   IMPLEMENTED
Review intelligence              IMPLEMENTED
Product-level analysis           IMPLEMENTED
Review-level traceability        IMPLEMENTED
Feature-level verification       COMPLETED
Final regression testing         REQUIRED/ONGOING
Final report alignment           REQUIRED
PPT preparation                  REQUIRED
```

The project should be considered **feature-complete for the locked
scope** once the final regression pass and documentation alignment are
completed.

------------------------------------------------------------------------

## License

This project is developed for academic purposes as part of a B.Tech CSE
(AI) major project.

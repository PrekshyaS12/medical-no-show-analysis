# Medical Appointment No-Show Analysis — EDA

An exploratory data analysis (EDA) project on real-world patient appointment data to understand the behavioural and demographic factors that drive appointment no-shows — a critical operational challenge in healthcare systems worldwide.

---

## Problem Statement

Analyze patient appointment data to identify the key factors influencing no-show behaviour and uncover patterns that can help healthcare providers reduce missed appointments and improve scheduling efficiency.

---

## Dataset

- **Source:** Kaggle — [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
- **Original file:** `KaggleV2-May-2016.csv`
- **Records:** ~110,000 medical appointments in Brazil (2016)
- **Target variable:** `No-show` — whether a patient missed their appointment (Yes/No)

**Key features:**
| Feature | Description |
|---|---|
| `Age` | Patient age |
| `Gender` | Male / Female |
| `ScheduledDay` | Day the appointment was booked |
| `AppointmentDay` | Day of the actual appointment |
| `Neighbourhood` | Patient's neighbourhood |
| `Scholarship` | Bolsa Família welfare programme enrollment |
| `Hipertension` | Hypertension diagnosis (1/0) |
| `Diabetes` | Diabetes diagnosis (1/0) |
| `Alcoholism` | Alcoholism flag (1/0) |
| `Handcap` | Disability flag |
| `SMS_received` | Whether patient received an SMS reminder |
| `No-show` | Target — whether patient missed appointment |

---

## Data Cleaning & Feature Engineering

- Converted `ScheduledDay` and `AppointmentDay` to datetime
- Computed **`waiting_days`** = days between scheduling and appointment
- Removed invalid records (negative waiting days, age outliers)
- Engineered features:
  - `is_weekend_appointment` — whether appointment falls on a weekend
  - `is_weekend_scheduled` — whether booking was made on a weekend
  - `has_chronic_disease` — combined flag for Hypertension, Diabetes, or Alcoholism
  - `age_group` — categorized into Child / Adult / Senior

---

## Key Findings

### Overall No-Show Rate
- **51,435** patients showed up (71.4%)
- **20,519** patients did not show up (28.6%)

### Univariate Analysis
- Female patients make significantly more appointments than male patients
- Most patients fall in the adult age range (18–60)
- The majority of appointments are scheduled with short waiting periods

### Bivariate Analysis
- **Waiting days** strongly correlate with no-shows — longer waiting time increases the probability of missing an appointment
- **Chronic disease patients** (hypertension, diabetes) attend more consistently than healthy patients — likely due to greater health urgency
- **SMS reminders** show interesting patterns when analyzed by day of week

### Multivariate Analysis
- **Day of week** significantly influences attendance — certain weekdays have notably higher no-show counts
- The interaction between **SMS received** and **day of week** reveals that reminders are more effective on some days than others
- Weekend appointments have a distinct attendance pattern compared to weekday appointments

---

## Visualizations Included

- No-show distribution (count plot)
- Gender distribution
- Age distribution (histogram with KDE)
- Waiting days distribution
- Age vs No-show (box plot)
- Waiting days vs No-show (box plot)
- Gender vs No-show
- Chronic disease vs No-show
- Day of week vs No-show (bar + grouped count plots)
- SMS received × Day of week interaction (multi-panel)

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Pandas, NumPy | Data cleaning and feature engineering |
| Seaborn, Matplotlib | Visualizations |
| Jupyter Notebook | Development environment |

---

## Project Structure

```
medical-no-show-analysis/
│
├── medical.ipynb        # Full EDA notebook
├── README.md
```

> **Note:** The dataset file `KaggleV2-May-2016.csv` is not included in this repo due to size. Download it from [Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments) and place it in the root directory before running the notebook.

---

## Business Implications

The analysis surfaces actionable insights for healthcare providers:

1. **Reduce waiting time** — shorter scheduling gaps significantly lower no-show risk
2. **Targeted SMS reminders** — reminders are more impactful for patients with longer wait times and on specific weekdays
3. **Age and chronic condition targeting** — younger, healthier patients are higher no-show risks and may benefit from additional follow-up
4. **Weekend scheduling** — requires separate strategy due to distinct attendance patterns

---

## Author

**Prekshya Siwakoti**
[GitHub](https://github.com/PrekshyaS12) | [LinkedIn](https://linkedin.com/in/prekshya-siwakoti-31ba1433b)

# 🏨 Hotel Booking & Revenue Performance Analysis Using EDA

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&size=21&pause=1000&color=0F766E&center=true&vCenter=true&width=750&lines=Turning+Hotel+Booking+Data+into+Business+Insights;Exploratory+Data+Analysis+with+Python;Understanding+Cancellations%2C+Revenue+%26+Seasonality;Data-Driven+Decisions+for+Hotel+Management](https://readme-typing-svg.demolab.com?font=Fira+Code\&size=21\&pause=1000\&color=0F766E\&center=true\&vCenter=true\&width=750\&lines=Turning+Hotel+Booking+Data+into+Business+Insights;Exploratory+Data+Analysis+with+Python;Understanding+Cancellations%2C+Revenue+%26+Seasonality;Data-Driven+Decisions+for+Hotel+Management)" alt="Typing SVG" />
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Project-EDA-0F766E?style=for-the-badge](https://img.shields.io/badge/Project-EDA-0F766E?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Domain-Hospitality-orange?style=for-the-badge](https://img.shields.io/badge/Domain-Hospitality-orange?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA](https://github.com/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA)">
&#x20;   \<img src="[https://img.shields.io/github/stars/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA?style=social](https://img.shields.io/github/stars/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA?style=social)" />
&#x20; \</a>
&#x20; \<a href="[https://github.com/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA/network/members](https://github.com/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA/network/members)">
&#x20;   \<img src="[https://img.shields.io/github/forks/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA?style=social](https://img.shields.io/github/forks/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA?style=social)" />
&#x20; \</a>
\</p>

\<p align="center">
&#x20; \<img src="[https://skillicons.dev/icons?i=python,jupyter,git,github,vscode](https://skillicons.dev/icons?i=python,jupyter,git,github,vscode)" />
\</p>

---

## 📌 Overview

Hotel Booking & Revenue Performance Analysis is an exploratory data analysis project focused on understanding hotel booking behaviour, cancellation patterns, revenue performance, and seasonal demand.

The project uses historical booking records from two hotels in Portugal: a City Hotel and a Resort Hotel, covering arrivals between July 2015 and August 2017.

The objective is to identify where hotels are losing revenue, which booking channels contribute to cancellations, how room prices change throughout the year, and what strategies management can use to improve business performance.

**Central business question:**

*How can hotel management use historical booking data to reduce cancellations, improve pricing decisions, and increase revenue?*

## 🎯 Project Objectives

- Understand hotel booking patterns and customer behaviour.
- Clean and prepare raw booking data for reliable analysis.
- Identify factors associated with booking cancellations.
- Evaluate revenue performance across City and Resort Hotels.
- Analyse ADR (Average Daily Rate) across different seasons.
- Compare market segments, distribution channels, countries, and agents.
- Identify seasonal demand and booking trends.
- Understand relationships between important business KPIs.
- Develop actionable recommendations for hotel revenue management.

## ✨ Key Features & Analysis

### 1. Data Loading & Cleaning

- Load and inspect the Hotel Booking Demand dataset.
- Examine dataset dimensions, data types, and memory usage.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Perform data consistency checks.
- Handle invalid ADR values and zero-night bookings.
- Identify data leakage and remove unnecessary columns.
- Perform feature engineering for business analysis.

### 2. Exploratory Data Analysis

- Univariate analysis of numerical and categorical variables.
- Bivariate analysis of cancellation and ADR patterns.
- Multivariate analysis of booking behaviour.
- Descriptive statistics and distribution analysis.
- Outlier detection using the IQR method.

### 3. Pivot Table Analysis

Eight business-focused pivot analyses:

| Analysis                           | Purpose                                |
| ---------------------------------- | -------------------------------------- |
| Revenue by Month × Hotel           | Compare monthly revenue performance    |
| Cancellation by Segment × Hotel    | Identify high-risk customer segments   |
| ADR by Season × Customer Type      | Understand seasonal pricing            |
| Bookings by Channel × Deposit Type | Examine booking and deposit patterns   |
| Revenue by Country × Hotel         | Identify valuable geographical markets |
| Lead Time by Segment × Hotel       | Understand advance booking behaviour   |
| Bookings by Month × Year           | Analyse trends and seasonality         |
| Lost Revenue by Segment × Hotel    | Identify revenue leakage               |

### 4. GroupBy Analysis

Performance comparisons across:

- Market segments
- Distribution channels
- Countries
- Customer types
- Hotel types
- Room types
- Travel agents

### 5. Data Visualization

- Bar charts
- Histograms
- Pie charts
- Scatter plots
- Box plots
- Correlation heatmaps
- Time-series line charts
- Interactive Plotly charts (optional)

### 6. Correlation Analysis

- Calculate Pearson correlation coefficients.
- Visualize relationships using a correlation heatmap.
- Identify numerical variables associated with cancellations.
- Examine factors related to ADR and revenue.
- Interpret correlations carefully without assuming causation.

### 7. Business Insights & Recommendations

Translate analytical findings into practical strategies involving cancellation management, direct booking optimization, seasonal pricing, customer retention, travel agent performance, and revenue improvement.

---

## 📊 Key Performance Indicators

The following results were obtained from the notebook after data cleaning.

| KPI                       |         Result |
| ------------------------- | -------------: |
| Original Bookings         |        119,390 |
| Cleaned Bookings          |         86,633 |
| Rows Removed              | 32,757 (27.4%) |
| Overall Cancellation Rate |         27.69% |
| Total Revenue             | €22.97 Million |
| Potential Revenue Lost    | €11.48 Million |
| Average Daily Rate (ADR)  |        €104.28 |
| Average Lead Time         |      80.3 Days |
| Average Length of Stay    |    3.52 Nights |
| Repeat Guest Rate         |          3.63% |

### Hotel-wise Performance

| Metric            |  City Hotel | Resort Hotel |
| ----------------- | ----------: | -----------: |
| Cancellation Rate |      30.20% |       23.71% |
| ADR               |     €109.32 |       €99.14 |
| Average Stay      | 3.00 Nights |  4.26 Nights |

*Note: Revenue and ADR figures are calculated from the cleaned dataset. Monetary values are treated as EUR for this analysis.*

## 🔍 Major Business Insights

### 1. Booking Cancellations Are a Major Revenue Challenge

Approximately 27.69% of cleaned bookings were cancelled, representing €11.48 million in estimated potential revenue loss.

**Recommendation:** Introduce lead-time-based cancellation controls, booking confirmations, and suitable advance payment policies.

### 2. Online Travel Agencies Contribute Significantly to Revenue Loss

Online Travel Agencies account for approximately 59.2% of bookings and 81% of the estimated lost revenue.

**Recommendation:** Improve booking conditions for high-risk online channels and encourage customers to book directly through the hotel.

### 3. Direct Bookings Show Better Performance

Direct bookings demonstrate a higher ADR of approximately €126.40 and a lower cancellation rate of approximately 15%.

**Recommendation:** Introduce direct-booking incentives, loyalty benefits, and exclusive website offers.

### 4. Resort Hotel Experiences Strong Seasonal Pricing

Resort Hotel ADR reaches approximately €195 during August, compared with around €50 in January.

**Recommendation:** Implement seasonal pricing strategies and attractive off-season packages.

### 5. Long Lead-Time Bookings Have Higher Cancellation Risk

Cancellation rates increase for bookings made further in advance.

**Recommendation:** Apply targeted confirmation and payment policies to long-lead-time bookings.

### 6. Repeat Customers Are More Reliable

Repeat guests represent approximately 3.63% of bookings, but their cancellation rate is around 8.2%, compared with 28.4% for other guests.

**Recommendation:** Strengthen customer loyalty programmes and offer value-added benefits to returning guests.

---

## 🛠 Tech Stack

| Technology       | Purpose                           |
| ---------------- | --------------------------------- |
| Python           | Core programming language         |
| Jupyter Notebook | Interactive analysis environment  |
| Pandas           | Data manipulation and analysis    |
| NumPy            | Numerical operations              |
| Matplotlib       | Data visualization                |
| Seaborn          | Statistical visualization         |
| Plotly           | Interactive charts                |
| Git              | Version control                   |
| GitHub           | Project hosting and collaboration |

### Libraries

```python
import os
import warnings
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.ticker as mtick
import seaborn as sns

from IPython.display import display, Markdown
```

Optional interactive visualization:

```python
import plotly.express as px
```

## 📂 Project Structure

```text
Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA/
│
├── Hotel_Booking_EDA_with_outputs.ipynb
│   └── Complete exploratory data analysis,
│       data cleaning, visualizations,
│       pivot tables, GroupBy and insights.
│
├── hotel_bookings.csv
│   └── Hotel Booking Demand dataset
│       (download separately if not included).
│
└── README.md
    └── Project documentation.
```

## ⚙️ How It Works

```text
          Raw Hotel Booking Data
                    |
                    ▼
             Data Loading
                    |
                    ▼
          Initial Data Exploration
                    |
                    ▼
             Data Cleaning
                    |
                    ▼
           Feature Engineering
                    |
                    ▼
          KPI Calculation
                    |
                    ▼
       Exploratory Data Analysis
                    |
                    ▼
           Pivot & GroupBy
                    |
                    ▼
          Data Visualization
                    |
                    ▼
          Correlation Analysis
                    |
                    ▼
       Business Insights & Findings
                    |
                    ▼
          Recommendations
```

### Workflow Explanation

1. **Data Collection:** Obtain the Hotel Booking Demand dataset.
2. **Data Loading:** Import the dataset using Pandas.
3. **Data Cleaning:** Handle missing values, duplicates, invalid records, and inconsistencies.
4. **Feature Engineering:** Create variables such as total guests, total nights, seasons, lead-time groups, and estimated revenue.
5. **KPI Calculation:** Calculate cancellation rate, ADR, revenue, and other performance indicators.
6. **EDA:** Explore booking distributions, customer behaviour, pricing, and cancellation patterns.
7. **Pivot & GroupBy:** Compare performance across hotels, channels, countries, and customer segments.
8. **Visualization:** Present important patterns through statistical and interactive charts.
9. **Correlation:** Examine relationships between numerical variables.
10. **Business Recommendations:** Convert findings into practical strategies for hotel management.

## ▶️ Installation & Setup

### Prerequisites

- Python 3.9 or above
- Jupyter Notebook or JupyterLab
- Git
- Internet connection for downloading the dataset if necessary

### 1. Clone the Repository

```bash
git clone https://github.com/Washim-8/Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA.git
```

### 2. Navigate to the Project

```bash
cd Hotel-Booking-and-Revenue-Performance-Analysis-using-EDA
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Activate on macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

For interactive Plotly charts:

```bash
pip install plotly
```

### 5. Download the Dataset

Download the **Hotel Booking Demand** dataset from Kaggle:

[Hotel Booking Demand Dataset – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

Extract the dataset and place `hotel_bookings.csv` in the same directory as the notebook.

The notebook also contains a fallback loader that attempts to retrieve the corresponding public dataset from the TidyTuesday GitHub repository when the local CSV is unavailable.

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 7. Run the Analysis

Open `Hotel_Booking_EDA_with_outputs.ipynb` and execute the notebook cells sequentially.

---

## 📸 Screenshots & Project Demo

Suggested screenshots to add:

| Screenshot                  | Description                               |
| --------------------------- | ----------------------------------------- |
| `dataset-overview.png`      | Initial dataset exploration               |
| `data-cleaning.png`         | Missing values and duplicate handling     |
| `kpi-dashboard.png`         | Overall hotel performance                 |
| `cancellation-analysis.png` | Cancellation patterns                     |
| `revenue-analysis.png`      | Hotel revenue comparisons                 |
| `seasonal-analysis.png`     | Monthly ADR and revenue trends            |
| `correlation-heatmap.png`   | Relationships between numerical variables |
| `business-insights.png`     | Final analytical findings                 |

Example Markdown:

```markdown
## 📸 Project Preview

![KPI Analysis](screenshots/kpi-dashboard.png)

![Cancellation Analysis](screenshots/cancellation-analysis.png)

![Revenue Analysis](screenshots/revenue-analysis.png)

![Correlation Heatmap](screenshots/correlation-heatmap.png)
```

### 🎬 Project Demo GIF Ideas

1. Raw dataset to cleaned dataset transformation.
2. Exploring hotel booking KPIs.
3. Comparing City Hotel and Resort Hotel performance.
4. Visualizing cancellation trends across booking channels.
5. Exploring monthly revenue and seasonal ADR patterns.

## 🚀 Future Improvements

- **Cancellation Prediction:** Develop classification models using Logistic Regression, Random Forest, and XGBoost to identify bookings with a higher cancellation risk.
- **Demand Forecasting:** Apply time-series models to forecast monthly bookings and hotel demand.
- **Dynamic Pricing:** Develop a pricing recommendation system using historical ADR, seasonality, and demand.
- **Customer Segmentation:** Apply K-Means clustering to identify customer groups and booking behaviour.
- **Interactive Dashboard:** Build a management dashboard using Power BI, Tableau, or Streamlit.
- **Advanced Revenue Analytics:** Incorporate room inventory, operational costs, and commissions to calculate actual occupancy, RevPAR, and profit.
- **Automated Reporting:** Generate periodic performance reports and business alerts.

## ⚠️ Limitations & Important Considerations

- The dataset covers two hotels in Portugal between July 2015 and August 2017.
- 2015 and 2017 are partial years, so annual comparisons require caution.
- Actual room inventory is unavailable. Occupancy and RevPAR are therefore calculated as relative proxies, not actual operational metrics.
- Revenue is estimated using ADR × total nights. Additional services, commissions, and operational costs are excluded.
- Lost revenue represents potential revenue from cancelled bookings, not guaranteed recoverable revenue.
- Duplicate removal may remove genuinely identical booking records.
- The currency is assumed to be EUR for reporting.
- Correlation indicates association, not causation.
- The unusually high cancellation rate for records marked Non-Refund requires further investigation.

---

## 👨‍💻 About the Developer

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=0F766E&center=true&vCenter=true&width=700&lines=Washim+Shaikh;AI%2FML+%7C+Computer+Vision;Full-Stack+Development;Building+Practical+AI+Applications](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=600\&size=18\&pause=1200\&color=0F766E\&center=true\&vCenter=true\&width=700\&lines=Washim+Shaikh;AI%2FML+%7C+Computer+Vision;Full-Stack+Development;Building+Practical+AI+Applications)" />
\</p>

I'm **Washim Shaikh**, a Computer Science Engineer based in Bengaluru, India, with a strong interest in **Artificial Intelligence, Machine Learning, Computer Vision, Data Analytics, and Full-Stack Development**.

I enjoy building practical applications that connect data, machine learning models, APIs, user interfaces, and deployment. I like exploring how technology can solve real-world problems and turn ideas into working software.

My experience spans AI/ML workflows, computer vision, web application development, and cloud computing. I continuously work on strengthening my technical skills through hands-on projects, internships, and independent learning.

### 🧠 Areas of Interest

- Artificial Intelligence & Machine Learning
- Computer Vision and Image Processing
- Deep Learning and Predictive Modelling
- Data Analytics and Exploratory Data Analysis
- Full-Stack Web Development
- Generative AI and Prompt Engineering
- Cloud Computing and Application Deployment

### 🛠️ Technical Skills

| Category              | Skills                                                    |
| --------------------- | --------------------------------------------------------- |
| Programming           | Python, JavaScript                                        |
| Web Development       | HTML, CSS, JavaScript, PHP, React, Next.js                |
| Backend & APIs        | Flask, FastAPI, Django                                    |
| AI & Machine Learning | TensorFlow, PyTorch, scikit-learn, XGBoost                |
| Computer Vision       | OpenCV, YOLO, Vision Transformers, dlib, face_recognition |
| Data Analytics        | Pandas, NumPy, Matplotlib, Seaborn, Plotly                |
| Databases             | MySQL, MongoDB                                            |
| Cloud & Tools         | AWS, Docker, Git, GitHub, VS Code, Linux                  |

### 🚀 Other Featured Projects

Some of my other projects explore practical applications of AI, computer vision, machine learning, and software development.

| Project                                                                                          | Description                                                     | Technologies                  |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- | ----------------------------- |
| [OmniDetect-AI](https://github.com/Washim-8/OmniDetect-AI)                                       | Object detection for image, video, and webcam input             | YOLOv11, SAHI, FastAPI, React |
| [StudentPredictorAI](https://github.com/Washim-8/StudentPredictorAI-Student-Performer-Predictor) | Machine learning application for student performance prediction | Python, Flask, scikit-learn   |
| [AvatarAI](https://github.com/Washim-8/AvatarAI)                                                 | AI media-processing pipeline for talking-avatar videos          | PyTorch, Wav2Lip, OpenCV      |
| [Driver Drowsiness Detection](https://github.com/Washim-8/Driver-Drowsiness-Detection-System)    | Real-time drowsiness detection using facial landmarks           | Python, OpenCV, dlib          |
| [FinTrackAI](https://github.com/Washim-8/FinTrackAI)                                             | Personal finance application with expense tracking              | Flask, SQLAlchemy, JavaScript |
| [Vision Transformer](https://github.com/Washim-8/Vision-Transformer-Image-Classification)        | Image classification using Vision Transformer architecture      | Python, PyTorch               |

[View all my GitHub repositories](https://github.com/Washim-8?tab=repositories)

### 💼 Professional Experience

**Trainee Machine Learning Engineer — Inventeron Technologies**
`19 Jan 2026 – 05 May 2026` · Bengaluru · On-site

Worked with machine-learning workflows involving data preprocessing, model development, and evaluation while applying engineering practices to practical AI/ML solutions.

**AWS Intern — iStudio**
`2025 – 2026` · Remote

Gained exposure to cloud-computing concepts, AWS fundamentals, deployment, and cloud services through structured training and internship activities.

**Front-End Web Development Intern — 1Stop.ai**
`Jul 2025 – Sep 2025` · Remote

Built responsive web applications, including a single-page website, personal expense tracker, and HTML to-do application.

**Back-End Web Development Intern — WoRisGo via 1Stop.ai**
`Jul 2025 – Sep 2025` · Remote

Worked on backend application development, including blogging, booking management, and task-management projects using PHP and MySQL.

**Machine Learning Intern — YHills**
`Dec 2024 – Feb 2025` · Remote

Worked with machine-learning workflows, including data preprocessing, model training, feature engineering, and model evaluation.

**Artificial Intelligence Intern — Coincent.ai**
`Apr 2024 – May 2024` · Remote

Developed foundational AI and Python skills through structured learning and practical internship projects.

### 🎓 Education

**B.E. – Computer Science & Engineering**
Bearys Institute of Technology, Mangalore · Visvesvaraya Technological University
`2022 – 2026` · **CGPA: 8.20/10**

### 📜 Certifications & Learning

- Advanced Prompt Engineering – Simplilearn
- Generative AI for Beginners – Simplilearn
- AI and Developer Productivity – LinkedIn
- Building a Data Analyst AI Agent – Analytics Vidhya
- Cybersecurity Fundamentals – CySecK
- Basics of Python – Infosys Springboard
- Cloud Computing – NPTEL
- Indian Startup & MSME Ecosystem in the Age of AI
- Virtual Labs Workshop
- Computer Literacy Course – NBCE

---

## 📬 Connect With Me

\<p align="center">   \<a href="[https://washims-portfolio.onrender.com/](https://washims-portfolio.onrender.com/)">     \<img src="[https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white](https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge\&logo=googlechrome\&logoColor=white)" />   \</a>   \<a href="[https://www.linkedin.com/in/washim-shaikh/](https://www.linkedin.com/in/washim-shaikh/)">     \<img src="[https://img.shields.io/badge/LinkedIn-0F766E?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-0F766E?style=for-the-badge\&logo=linkedin\&logoColor=white)" />   \</a>   \<a href="[https://github.com/Washim-8](https://github.com/Washim-8)">     \<img src="[https://img.shields.io/badge/GitHub-0F766E?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-0F766E?style=for-the-badge\&logo=github\&logoColor=white)" />   \</a>   \<a href="mailto\:washimshaikh33\@gmail.com">     \<img src="[https://img.shields.io/badge/Email-0F766E?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/Email-0F766E?style=for-the-badge\&logo=gmail\&logoColor=white)" />   \</a>   \<a href="[https://washims-portfolio.onrender.com/resume/washim-shaikh-resume.pdf](https://washims-portfolio.onrender.com/resume/washim-shaikh-resume.pdf)">     \<img src="[https://img.shields.io/badge/Resume-0F766E?style=for-the-badge&logo=readthedocs&logoColor=white](https://img.shields.io/badge/Resume-0F766E?style=for-the-badge\&logo=readthedocs\&logoColor=white)" />   \</a> \</p>

- **Email:** [washimshaikh33@gmail.com](mailto\:washimshaikh33@gmail.com)
- **GitHub:** [Washim-8](https://github.com/Washim-8)
- **LinkedIn:** [Washim Shaikh](https://www.linkedin.com/in/washim-shaikh/)
- **Portfolio:** [washims-portfolio.onrender.com](https://washims-portfolio.onrender.com/)

---

## 📊 GitHub Statistics

\<p align="center">   \<img height="170" src="[https://github-readme-stats.vercel.app/api?username=Washim-8&show_icons=true&include_all_commits=true&hide_border=true&theme=default](https://github-readme-stats.vercel.app/api?username=Washim-8\&show_icons=true\&include_all_commits=true\&hide_border=true\&theme=default)" />   \<img height="170" src="[https://github-readme-stats.vercel.app/api/top-langs/?username=Washim-8&layout=compact&langs_count=8&hide_border=true&theme=default](https://github-readme-stats.vercel.app/api/top-langs/?username=Washim-8\&layout=compact\&langs_count=8\&hide_border=true\&theme=default)" /> \</p>

\<p align="center">   \<img src="[https://github-readme-streak-stats.herokuapp.com/?user=Washim-8&theme=default&hide_border=true](https://github-readme-streak-stats.herokuapp.com/?user=Washim-8\&theme=default\&hide_border=true)" /> \</p>

---

\<p align="center">
&#x20; \<b>Turning Data into Insights. Insights into Decisions.\</b>
&#x20; \<br>
&#x20; Built with Python, curiosity, and a passion for data analytics.
\</p>

\<p align="center">
&#x20; If you find this project useful, consider giving the repository a ⭐.
\</p>

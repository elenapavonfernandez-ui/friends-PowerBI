# 📊 Friends Dashboard: Power BI

> **Team project** · Patricia Merchán & Elena Pavón

A data analysis project inspired by the world of *Friends*.
We explored episode, dialogue and audience data using **Power BI** as our main modeling and visualization tool. From several datasets, we built an interactive dashboard to analyze audience behavior, each character's narrative weight and how the show evolved across seasons.

The result combines data cleaning, advanced calculations and visual storytelling, aimed at extracting clear, actionable insights about one of the most iconic TV shows ever.

---

## 🎯 Main goal

Demonstrate technical Power BI skills to:

- Manage and model complex data sources
- Clean and transform data with calculated columns and DAX measures
- Design visualizations that tell a clear, engaging and accessible story
- Apply advanced calculations, such as conditional translations and comparative analysis of episode success

---

## 🧩 Detailed objectives

### 📥 Data import and management
- Download and store the datasets locally
- Import them into Power BI Desktop
- Review data types, column formats and regional settings
- Model the data and relationships between tables (episodes, quotes, audience, emotions)
- Add new columns with Power Query
- Additional transformations: splitting columns by delimiter, text cleaning, value normalization

### 📐 Advanced calculations and transformations
- Calculated columns to:
  - Automatically translate episode synopses from English to Spanish when needed
  - Identify the most and least successful episodes by audience
- Row-level aggregations based on defined criteria
- Conditional logic to classify episodes, seasons and settings
- Dataset preparation to support the dashboard's narrative analysis

### 📊 Core visualizations
- **KPIs / big numbers:** average audience, total number of episodes
- **Bar charts:** comparisons between characters, seasons or categories
- **Line charts:** audience evolution over time
- **Histograms:** audience distribution
- **Pie and donut charts:** proportions between categorical variables

### 🎨 Custom visuals
- DAX measures for dynamic metrics
- Donut charts
- Custom tooltips
- Full dashboard design and first draft
- Images and visual elements
- Consistent KPI formatting

### 🎛️ Filters and interactivity
- Top N filters
- Season filters
- Interactive slicers
- Tooltips to improve the user experience

### 🎯 Our own angle
- Our own approach to the analysis
- Dashboards designed to make insights easy to understand
- Balance between technical analysis and visual narrative

---

## ⭐ Highlighted insights: the audience pulse

- Average audience and total number of episodes
- How audience interest evolved across seasons
- Popularity peaks and the most and least successful episodes

---

## 📊 Datasets

- `friends_episodes_v3`
- `friends_info`
- `friends_quotes`

These datasets were combined and related in Power BI to build a coherent data model for cross-analysis of episodes, audience, dialogue and emotions.

---

## 🎨 Design

- Color palette inspired by the show
- Visual containers and careful layout
- Clear navigation and intuitive user experience
- Consistent, on-theme design

---

## 🛠️ Technical challenges solved

- **Data cleaning:** inconsistent character names
- **Data modeling:** relationships across multiple tables
- **Advanced calculations:** classifying settings by keywords, translating synopses, automatically flagging the most and least successful episodes

---

## 📁 Repository structure

```
├── datasets/               # Original Kaggle datasets
├── imagenes/               # Images used in the dashboard
└── dashboard friends.pbix  # Power BI file: model, visuals and final dashboard
```

## 🖼️ Screenshots

<img width="1413" height="795" alt="Friends dashboard, page 1" src="https://github.com/user-attachments/assets/95646c5f-aeee-42a0-b537-95dd8fadee66" />

<img width="1415" height="796" alt="Friends dashboard, page 2" src="https://github.com/user-attachments/assets/e9a4644e-896b-4601-9724-3887a7565e40" />

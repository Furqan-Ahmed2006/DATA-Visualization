# 📊 Netflix Data Analysis

A comprehensive data analysis project exploring Netflix content using Python, Pandas, and Matplotlib. This project cleans, analyzes, and visualizes Netflix shows and movies data to uncover insights about content distribution, trends, and patterns.

## 📋 Project Overview

This analysis pipeline processes Netflix data to answer key questions about:
- Content distribution (Movies vs TV Shows)
- Temporal trends in content addition
- Geographic distribution of content
- Popular genres and ratings
- Duration patterns
- Top contributors (directors)

## 🚀 Features

### Data Cleaning
- Handles missing values in critical columns
- Parses and standardizes date formats
- Extracts numerical duration data (minutes for movies, seasons for TV shows)
- Normalizes country and genre information
- Removes invalid or incomplete records

### Visualizations Generated

1. **Movies vs TV Shows Distribution** (`Movies Vs TV shows.png`)
   - Bar chart comparing content types
   - Quick overview of platform's content mix

2. **Content Added Per Year** (`Year.png`)
   - Line chart showing yearly content addition trends
   - Identifies growth patterns and platform expansion

3. **Top 10 Countries by Content** (`Most Countries.png`)
   - Bar chart of countries with most Netflix content
   - Highlights geographic production distribution

4. **Top 10 Genres** (`Top Genre.png`)
   - Horizontal bar chart of most common genres
   - Shows content categorization preferences

5. **Average Duration Comparison** (`Time_Duration.png`)
   - Dual bar chart comparing movie lengths vs TV show seasons
   - Provides content consumption expectations

6. **Movie Duration Distribution** (`Distributed_Time.png`)
   - Histogram of movie lengths
   - Filters outliers (>500 minutes)
   - Shows typical movie runtime patterns

7. **Ratings Distribution** (`Ratings.png`)
   - Pie chart of content ratings
   - Shows age-based content categorization

8. **Top 10 Directors** (`Directors.png`)
   - Horizontal bar chart of most prolific directors
   - Identifies key content creators

9. **Ratings by Content Type** (`Rating_Distribution.png`)
   - Stacked bar chart comparing ratings across movies and TV shows
   - Shows rating preferences by content type

## 🔧 Installation

### Prerequisites
- Python 3.7+
- Required libraries: pandas, matplotlib

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/netflix-data-analysis.git
cd netflix-data-analysis
```

2. **Install dependencies**
```bash
pip install pandas matplotlib openpyxl
```

3. **Prepare data file**
Ensure `netflix-Data.csv` is in the project directory (tab-separated format)

4. **Run the analysis**
```bash
python netflix_analysis.py
```

## 📦 Dependencies

```
pandas>=1.3.0
matplotlib>=3.4.0
openpyxl>=3.0.0  # For Excel export
```

## 📁 Project Structure

```
netflix-data-analysis/
├── netflix_analysis.py      # Main analysis script
├── netflix-Data.csv         # Input dataset (tab-separated)
├── Clean-DATA.xlsx          # Cleaned data output
├── Movies Vs TV shows.png   # Visualization outputs
├── Year.png
├── Most Countries.png
├── Top Genre.png
├── Time_Duration.png
├── Distributed_Time.png
├── Ratings.png
├── Directors.png
├── Rating_Distribution.png
└── README.md                # Documentation
```

## 💡 Key Insights Generated

The analysis provides answers to questions like:

- **Content Mix**: What's the proportion of movies vs TV shows?
- **Growth Trends**: How has Netflix content library evolved over years?
- **Global Presence**: Which countries produce most Netflix content?
- **Popular Categories**: What are the dominant genres and ratings?
- **Content Length**: What's the typical movie duration and TV show season count?
- **Top Contributors**: Which directors have most titles on Netflix?

## 🛠️ Data Processing Details

### Cleaning Steps
1. Remove rows with missing critical data
2. Convert date_added to datetime format
3. Extract numerical duration values
4. Split and clean country field (take first country)
5. Extract main genre from listed_in
6. Create separate duration columns for movies and TV shows

### Analysis Calculations
- Average movie duration
- Average TV show seasons
- Content count by year, country, genre
- Rating distributions
- Director contributions

## 📊 Sample Output

```
Average Movie Duration: 99.2 minutes
Average TV Show Seasons: 1.80
```

## 🔍 Future Enhancements

- [ ] Add interactive visualizations with Plotly
- [ ] Implement statistical analysis of trends
- [ ] Create dashboard with Streamlit
- [ ] Add correlation analysis between variables
- [ ] Include text analysis of descriptions
- [ ] Time series forecasting of content addition
- [ ] Network analysis of cast and directors

## ⚠️ Notes

- The script assumes tab-separated input file (`sep="\t"`)
- Movie durations >500 minutes are filtered out in histogram
- First country is taken when multiple countries are listed
- First genre is considered the main genre
- Unknown ratings are filled as "Unknown" for analysis


---

**Data Source**: Netflix dataset (ensure compliance with Netflix's terms of service when using this analysis)

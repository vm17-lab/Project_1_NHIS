# Project_1_NHIS
# 🚲 Bike Sharing Analysis — Project 1

## 📌 Overview

This project analyzes **bike sharing rental data** collected on an hourly basis, covering patterns in ridership behavior based on time, weather conditions, temperature, holidays, and user type (casual vs. registered). The data spans from **January 2011** and includes over **1,000 hourly records** across multiple processed datasets.

The analysis uses **Microsoft Excel** for data wrangling, pivot table summaries, and an interactive dashboard, with findings presented in a **PowerPoint presentation**.

---

## 📊 Dataset Description

The project uses three raw datasets and one final consolidated dataset:

### `dataset_1.xlsx` — Time & Weather Features
| Column | Description |
|---|---|
| `instant` | Record index |
| `dteday` | Date of the record |
| `hr` | Hour of the day (0–23) |
| `holiday status` | Whether the day is a holiday (`Holiday` / `No Holiday`) |
| `weekday` | Day of the week (e.g., Sunday, Monday…) |
| `weather` | Weather condition (e.g., `Clear Sky`, `Misty Sky`) |
| `temp` | Normalized temperature (0–1 scale) |
| `weekday vs weekend` | Derived column — `Weekday` or `Weekend` |

> **Rows:** 610 &nbsp;|&nbsp; **Sheets:** Raw data + Weather-wise Temp pivot + Holiday pivot

---

### `dataset_2.xlsx` — Ridership & Environment Features
| Column | Description |
|---|---|
| `instant` | Record index |
| `atemp` | Normalized "feels like" temperature |
| `hum` | Humidity level (normalized) |
| `windspeed` | Wind speed (normalized) |
| `casual` | Count of casual (non-registered) users |
| `registered` | Count of registered users |
| `cnt` | Total bike rentals (`casual + registered`) |
| `Temperature Intensity` | Derived column — `Cold` / `Mild` / `Hot` |

> **Rows:** 610 &nbsp;|&nbsp; **Sheets:** Raw data + Multiple pivot summaries (cnt by temperature, avg windspeed/humidity by temperature)

---

### `dataset_3.xlsx` — Merged & Enriched Dataset
A joined dataset combining columns from dataset_1 and dataset_2, with an added `Month` column.

| Additional Columns | Description |
|---|---|
| `Month` | Month name (e.g., `January`) |
| `atemp` | Feels-like temperature |
| `hum` | Humidity |
| `windspeed` | Wind speed |
| `casual` / `registered` / `cnt` | Rental counts |

> **Rows:** 390 &nbsp;|&nbsp; **Sheets:** Raw data + Weather pivot + additional analysis sheets

---

### `Final_Dataset_.xlsx` — Final Consolidated Dataset
The complete merged dataset used for the final dashboard.

> **Rows:** 1,000 &nbsp;|&nbsp; **Sheets:** Final Dataset, Unique Value, **Bike Sharing Dashboard** (interactive Excel dashboard)

---

## 📁 Repository Structure

```
Project_1_NHIS/
│
├── dataset_1.xlsx              # Time, weather, and holiday features (610 rows)
├── dataset_2.xlsx              # Ridership counts and environmental features (610 rows)
├── dataset_3.xlsx              # Merged and enriched dataset with Month column (390 rows)
├── Final_Dataset_.xlsx         # Final dataset + interactive Excel dashboard (1000 rows)
├── Bike Sharing Analysis.pptx  # Presentation with key insights and visualizations
├── LICENSE                     # MIT License
└── README.md
```
---

## 🚀 How to Use

1. **Clone the repository:**
   ```bash
   git clone https://github.com/vm17-lab/Project_1_NHIS.git
   cd Project_1_NHIS
   ```

2. **Explore the datasets:**
   - Open `dataset_1.xlsx`, `dataset_2.xlsx`, or `dataset_3.xlsx` to examine the raw and pivot data
   - Open `Final_Dataset_.xlsx` → navigate to the **Bike Sharing Dashboard** sheet for the interactive view

3. **View the presentation:**
   - Open `Bike Sharing Analysis.pptx` for a summarized walkthrough of the project findings

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

> ⭐ If you found this project useful, consider giving it a star on [GitHub](https://github.com/vm17-lab/Project_1_NHIS)!

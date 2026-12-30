
# Jal Astra – HMPI

### Heavy Metal Pollution Index Based Water Quality Monitoring & Health Risk Assessment

## Overview

Jal Astra – HMPI is a web-based water quality monitoring and assessment system designed to analyze heavy metal contamination in water sources and visualize location-wise pollution and potential health risks.

The system allows users to upload water quality datasets in CSV format, analyze heavy metal parameters, calculate pollution risk scores, and visualize results through interactive maps, charts, and reports.

The platform aims to make water quality assessment more accessible, understandable, and data-driven.

## Key Features

- **CSV Data Upload:** Upload water quality datasets for analysis.
- **Data Validation:** Validate uploaded CSV files before processing.
- **HMPI Calculation:** Calculate Heavy Metal Pollution Index using configurable formulas and parameter weights.
- **Health Risk Assessment:** Evaluate potential pollution-related health risks using configurable risk thresholds.
- **Interactive Heatmap:** Visualize location-wise pollution levels geographically.
- **Location-Based Analysis:** View individual location markers and their corresponding water quality information.
- **Dynamic Reports:** Generate reports and graphical representations of analysis results.
- **Data Export:** Export processed analysis data in CSV format.

## Technology Stack

| Component               | Technology             |
| ----------------------- | ---------------------- |
| Frontend                | HTML, CSS, JavaScript  |
| Backend                 | PHP                    |
| Database                | MySQL (authentication) |
| Browser Storage         | LocalStorage           |
| Development Environment | XAMPP                  |
| Data Input              | CSV                    |

## Project Workflow

1. User accesses the Jal Astra platform.
2. User uploads a water quality CSV dataset.
3. The system validates the uploaded data.
4. Heavy metal parameters are processed.
5. HMPI scores and potential health-risk assessments are calculated.
6. Results are displayed through interactive maps, heatmaps, and charts.
7. Users can view reports and export analyzed data.

## Installation & Setup

### Prerequisites

- XAMPP
- PHP
- MySQL
- Modern web browser
- Git

### Steps to Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/muskansharma1904/HMPI.git
```

**2. Move the project**

Place the project folder inside:

```text
C:\xampp\htdocs\
```

**3. Start XAMPP**

Start:

- Apache
- MySQL (required for database-backed authentication)

**4. Configure the database**

Configure the MySQL connection according to the project's database settings.

The authentication database is named `login_hmpi` and uses the `usern` table.

**5. Open the application**

Visit:

```text
http://localhost/HMPI/
```

## Sample Dataset

A sample CSV dataset is included for testing the platform's data-processing functionality.

The sample dataset contains:

- 12 locations around the Amravati region.
- 9 heavy metal parameters.
- Synthetic water-quality readings.

**Note:** Sample readings are synthetically generated for testing and demonstration of data processing. They do not represent actual laboratory measurements or verified water quality conditions.

## Important Notes

- The application processes user-uploaded datasets.
- Current browser-side data persistence uses LocalStorage.
- Authentication uses the configured MySQL database.
- HMPI formulas, weights, and risk thresholds are configurable starting settings and should not be interpreted as universally validated regulatory standards.
- Health-risk outputs are analytical estimates, not medical diagnoses or certified water-safety determinations.

## Future Scope

- Integration with verified real-world water quality datasets.
- Centralized database storage for analysis records.
- Advanced statistical and machine learning-based contamination prediction.
- Real-time water quality monitoring integration.
- Improved geographical analysis and reporting.
- Multilingual accessibility.

## Project Objective

The objective of Jal Astra – HMPI is to provide an accessible platform for identifying potential heavy metal contamination patterns, understanding location-wise water quality variations, and supporting data-driven environmental assessment.

---

**Project Name:** Jal Astra – HMPI

**Domain:** Environmental Monitoring | Water Quality Analysis | Data Analytics

**Status:** Ongoing Development

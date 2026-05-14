# AdventureWorks Business Intelligence Report

## Project Overview
This project provides a comprehensive analysis of sales, product performance, and customer demographics for the AdventureWorks company. It transforms raw CSV data into an interactive executive dashboard to drive data-driven decision-making.

**Note:** This project was developed as part of a professional development course on Udemy, "Microsoft Power BI Desktop for Business Intelligence - By Maven Analytics, Chris Dutton & Aaron Parry". I have extended the core requirements by implementing environment-agnostic data modeling and advanced parameterization for portability. While the core data and concepts were part of the course, I also implemented custom parameterization and advanced Git-friendly project structures (.pbip) to demonstrate production-ready deployment practices.

## Key Features
* **Dynamic Data Pipeline:** Uses Power Query parameters (`BaseFilePath`) to allow for seamless local environment setup.
* **Star Schema Modeling:** Implemented a robust relational model with clear Fact and Dimension tables.
* **Time Intelligence:** Custom DAX measures for Year-over-Year (YoY) growth, rolling averages, and YTD totals.
* **Automated Folder Ingestion:** Uses the `Folder.Files` connector to automatically aggregate multiple monthly sales files.

## Technical Stack
* **Power BI Desktop**
* **Power Query (M)**
* **DAX**
* **Data Source:** AdventureWorks CSV Dataset

## Setup Instructions
To view this report on your local machine:
1.  Clone this repository to your computer.
2.  Open the `.pbip` (or `.pbit`) file in the `src` folder.
3.  When prompted (or via **Edit Parameters**), update the **BaseFilePath** to the location of the `data` folder on your machine.
    * *Example:* `C:\Users\YourName\Documents\demo_adventureworks\data`
4.  Click **Apply Changes** to refresh the data links.

## Repository Structure
* `data/`: Raw CSV data files.
* `src/`: The Power BI Project files (Metadata and Model).
* `docs/`: Supporting documentation and wireframes.
* `icons/`: Custom UI assets used in the dashboard.

## Licensing & Credits
* Data Source: This project uses the AdventureWorks dataset, a fictional dataset provided by Microsoft for training purposes.
* Course Credit: The core curriculum, data architecture, and dashboard design were developed as part of the "Microsoft Power BI Desktop for Business Intelligence" course by Maven Analytics.
* Usage: This repository is intended for portfolio and educational purposes only. The underlying data and specific project prompts are the intellectual property of Maven Analytics and Microsoft. The parameterization logic and Git-specific configurations (.pbip) are my own contributions.
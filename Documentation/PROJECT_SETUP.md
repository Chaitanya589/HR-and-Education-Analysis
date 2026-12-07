# Project Setup Guide – HR & Education Analytics

## 1. Project Requirements

To open and explore this project, you need:

- Microsoft Power BI Desktop.
- The project PBIX file.
- The CSV datasets included in the repository.

## 2. Repository Contents

The repository contains:

- `HR and Education.pbix` – Power BI report file.
- `Dataset/` – CSV source datasets.
- `Screenshots/` – Dashboard preview images.
- `Documentation/` – Project and technical documentation.
- `README.md` – Project overview and instructions.

## 3. Download the Project

1. Open the GitHub repository.
2. Select the Code option.
3. Download the repository as a ZIP file.
4. Extract the ZIP file to your computer.

Alternatively, clone the repository using Git:

```bash
git clone https://github.com/Chaitanya589/HR-and-Education-Analysis.git
```

## 4. Open the Power BI Report

1. Open Microsoft Power BI Desktop.
2. Select **File → Open**.
3. Browse to the extracted project folder.
4. Open `HR and Education.pbix`.

## 5. Connect the Dataset

If Power BI displays a source-path error:

1. Open Power BI Desktop.
2. Select **Transform data**.
3. Open **Data source settings** or review the relevant Power Query source steps.
4. Update the CSV file paths to point to the extracted `Dataset` folder.
5. Apply the changes.

The exact steps may vary depending on how the original PBIX queries were configured.

## 6. Refresh the Report

After confirming the dataset paths:

1. Select **Close & Apply** if Power Query changes were made.
2. Select **Refresh** in Power BI Desktop.
3. Wait for the data refresh to finish.
4. Review the report pages and check that visuals display correctly.

## 7. Explore the Dashboard

Navigate through the report pages to explore:

- Management Overview.
- Dax Measures.
- Business questions to investigate.
- Charts.
- Inshights & Recommendations.

Use available filters and visual interactions to investigate different aspects of the data.

## 8. Troubleshooting

### Data source not found
Check that the CSV files are present in the extracted Dataset folder and update the source paths.

### Visuals show errors
Check the source queries, table names, column names, and data types.

### Refresh fails
Review Power Query errors and confirm that the source files are accessible.

### Measures show unexpected results
Review the DAX formulas, filter context, relationships, and source data.

## 9. Project Repository

GitHub: https://github.com/Chaitanya589/HR-and-Education-Analysis

**Author:** Chaitanya Vijay Patil

**Tool:** Microsoft Power BI Desktop
# MSCS 634 — Project Deliverable 4: Final Retail Data Mining

Student: Bharath Kumar Origanti | University of the Cumberlands | MSCS 634

## What is included
- `MSCS634_Deliverable4_Consolidated_Analysis.ipynb`: executable end-to-end workflow (cleaning, EDA, regression, classification, clustering and attribute association mining).
- `MSCS634_Deliverable4_Final_Report.docx`: APA-style written report and charts.
- `MSCS634_Deliverable4_Final_Presentation.pptx`: slide deck for a 5–7-minute recorded presentation.
- `MSCS634_Deliverable4_Presentation_Script.txt`: prepared speaking notes.
- `requirements.txt`: Python dependencies.
- `classification_f1.png`, `cluster_medians.png`: charts reproduced from verified Deliverable 3 result values.

## Dataset
1,200 rows, 11 fields; carried forward from earlier coursework. The dataset itself is in prior repository: https://github.com/bharathkumar0195/MSCS634_Project_Deliverable_3. Download `retail_sales_cleaned.csv` and place it next to the notebook, or allow the notebook to download it from GitHub at first run. Its independent external origin has not been confirmed.

## Running on Windows / VS Code
1. Open this directory in VS Code.
2. In Terminal run `py -m pip install -r requirements.txt`.
3. Open `.ipynb`, choose Python kernel and click **Restart & Run All**.
4. Confirm no errors; inspect the new files in `outputs/`. Save (`Ctrl+S`) with outputs visible.
5. Record actual regression metrics in the report before submitting. Never assume the previous classification results will match a new pipeline configuration exactly.

## Previously verified results
From Deliverable 3 (https://github.com/bharathkumar0195/MSCS634_Project_Deliverable_3): logistic regression classification F1=.563, untuned tree F1=.556, tuned tree F1=.538; majority-class test accuracy=.520. K-means k=2 silhouette=.313; cluster median revenues $615.85 and $150.92. 27 qualifying transaction-attribute association rules. No genuine multi-product basket association claims are possible.

## Important limitations
New regression scores are **not pre-generated**; they must be computed on your laptop. The slides and report use verified Deliverable 3 statistics and do not invent regression results. The assignment also requires a **5–7-minute recorded video**; the PowerPoint and script are supporting materials, **not** a replacement for the recording.

## Video and submission
1. Record a 5–7-minute narration using PowerPoint (or ScreenPal if required by your instructor), showing results and key takeaways.
2. Upload notebook, source dataset, requirements, README, Word/PDF report, slides, and video or an accessible video link to your new public GitHub repository.
3. Submit **that new GitHub repository URL** in Blackboard; if Blackboard explicitly requests attachment too, attach the report.

## AI-assistance disclosure
An AI tool helped draft project narration, code scaffolding and report formatting. Every executable result should be checked against a local notebook run; any claimed metrics must come from the submitted reproducible analysis.

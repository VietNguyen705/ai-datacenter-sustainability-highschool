# Mapping the Environmental Footprint of AI Data Centers

A 10-week summer research project for high school students.

Title: Mapping the Environmental Footprint of AI Data Centers: A Geographic Analysis of Carbon Emissions and Water Stress.

Research question: Which U.S. states face the greatest combined sustainability risk from AI data center growth, considering carbon emissions and water stress?

Sub-questions:

- **RQ1:** Which states have the highest projected AI server activity, emissions, and water stress?
- **RQ2:** Can we combine these indicators into a single sustainability risk score and rank states?
- **RQ3:** Could moving data centers to different states reduce environmental impact?

## How to start

1. Open `ai_datacenter_sustainability.ipynb` -- or launch it directly in Colab: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VietNguyen705/ai-datacenter-sustainability-highschool/blob/main/ai_datacenter_sustainability.ipynb)
2. No GPU needed -- a standard CPU runtime is fine.
3. Fill in every TODO cell from top to bottom.

Ask your instructor if stuck.

## 4 Big Steps

1. **Background + Data** -- Learn what AI data centers are and why they consume electricity and water. Do the literature review (8-12 papers). Gather the per-state energy, water, and emissions data.
2. **Exploratory + Geographic Analysis** -- Explore the data with charts (emissions, water footprint, server density, water stress) and map it across U.S. states.
3. **Risk + Modeling** -- Build a combined sustainability risk score, rank states, train a model to predict risk category, and run relocation "what-if" scenarios.
4. **Write Report** -- Draft the IEEE paper, polish figures and maps, and prepare the poster and presentation.

## 10-Week Plan

<table>
  <thead>
    <tr><th>Step</th><th>Week</th><th>Tasks</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2"><b>Background + Data</b></td>
      <td>1</td>
      <td>Understand AI data centers and sustainability. Learn why AI models need large compute, why data centers consume water, and what a carbon footprint is. Write a 2-page background report</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Literature review: read 8-12 papers. Build a literature review matrix (Paper / Dataset / Main Finding / Limitation)</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Exploratory + Geographic Analysis</b></td>
      <td>3</td>
      <td>Gather datasets: PEESE AI Server Analysis (energy, water, climate) and WRI Aqueduct (water stress). Build a dataset inventory</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Exploratory data analysis with pandas, matplotlib, seaborn. At least 5 charts: emissions by state, water footprint, AI server deployment, water stress ranking, correlation heatmap</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Exploratory + Geographic Analysis</b></td>
      <td>5</td>
      <td>Geographic mapping with GeoPandas and Plotly. Create 3-5 U.S. maps of AI server concentration, carbon footprint, and water stress</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Environmental risk analysis. Build a risk score (0.4 x water stress + 0.3 x carbon intensity + 0.3 x AI server density) and rank the states</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Risk + Modeling</b></td>
      <td>7</td>
      <td>Predictive modeling. Predict environmental risk category (Low / Medium / High) with Logistic Regression and Random Forest. Build a model performance table</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Scenario analysis. What happens if AI data centers are moved? Compare states such as Texas, Virginia, California, and Washington with "what-if" scenarios</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Write Report</b></td>
      <td>9</td>
      <td>Results and discussion. Which locations are most sustainable or most vulnerable? How do water and carbon impacts interact? Discuss sustainable AI, responsible infrastructure, and environmental justice</td>
    </tr>
    <tr>
      <td>10</td>
      <td>Final IEEE paper, slide presentation, and poster (Abstract, Introduction, Background, Literature Review, Problem Definition, Methodology, Experimental Design, Results, Geographic Analysis, Discussion, Limitations, Conclusion)</td>
    </tr>
  </tbody>
</table>

## Methods

- **Literature review:** 8-12 papers on the environmental impact of AI servers and geographic deployment.
- **Exploratory data analysis:** pandas, matplotlib, and seaborn for per-state emissions, water, and server-density charts.
- **Geographic mapping:** GeoPandas and Plotly choropleth maps of the United States.
- **Risk analysis:** weighted sustainability risk score combining water stress, carbon intensity, and AI server density.
- **Predictive modeling:** Logistic Regression and Random Forest to classify states into Low / Medium / High risk.
- **Scenario analysis:** relocation "what-if" comparisons across states.

## Data Sources

- **AI servers:** [PEESE US AI Server Analysis](https://github.com/PEESEgroup/US-AI-Server-Analysis) (energy, water, and climate impacts, 2024-2030).
- **Water stress:** [WRI Aqueduct Global Maps 3.0](https://www.wri.org/data/aqueduct-global-maps-30-data).
- **Optional:** [Water Efficient Dataset for African Countries](https://huggingface.co/datasets/PengfeiLi/WaterEfficientDatasetForAfricanCountries).
- **Background reading:** *Environmental Burden of United States Data Centers in the Artificial Intelligence Era* (arXiv), *Sustainable AI: Environmental Implications, Challenges and Opportunities* (arXiv), *Environmental Impact and Net-Zero Pathways for Sustainable Artificial Intelligence Servers* (Nature).

## Deliverables

- A complete IEEE-style workshop paper (4-6 pages)
- Data analysis results, visualizations, and U.S. maps
- A presentation/poster (10-12 slides)
- Potential submission to: IEEE Student Conference, Science Fair, Junior Science & Humanities Symposium (JSHS), Regeneron STS, or a local university research symposium.

## IEEE Paper Template

https://www.ieee.org/conferences/publishing/templates.html

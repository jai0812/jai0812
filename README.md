<!-- HEADER -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rounded&color=0:0d1117,100:16324f&height=200&section=header&text=Jai%20Sharma&fontSize=58&fontColor=e6edf3&fontAlignY=42&desc=Machine%20Learning%20%C2%B7%20Data%20Science%20%C2%B7%20Data%20Engineering%20%C2%B7%20Finance&descSize=16&descAlignY=67" alt="Jai Sharma — Machine Learning, Data Science, Data Engineering, and Finance" />

<br/>
<br/>

**From raw data to reliable models and informed decisions.**

Building practical projects at the intersection of intelligent systems, data infrastructure, and financial analytics.

<br/>

<a href="https://sharmajai.com">
  <img src="https://img.shields.io/badge/Portfolio-Visit%20My%20Website-16324f?style=flat-square&logo=safari&logoColor=white" alt="Portfolio" />
</a>
&nbsp;
<a href="https://www.linkedin.com/in/jaisharma08122002/">
  <img src="https://img.shields.io/badge/LinkedIn-Let's%20Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
&nbsp;
<a href="https://github.com/jai0812?tab=repositories">
  <img src="https://img.shields.io/badge/GitHub-Explore%20Projects-30363d?style=flat-square&logo=github&logoColor=white" alt="GitHub projects" />
</a>

</div>

<br/>

## About Me

Graduate student in **Applied Data Analytics at Boston University**, with a background in Computer Science and Engineering.

My interests span the full data workflow: preparing datasets, building pipelines, training models, and communicating results. I’m especially interested in applying these skills to **financial data and business decisions**.

> Clean data. Thoughtful models. Useful outcomes.

## Featured Projects

<a href="https://browserpool.sharmajai.com">
  <img src="assets/browserpool/social-preview.png" width="100%" alt="BrowserPool: 'Keep enough browsers ready. Stop paying for the rest.' After a surge, the ordinary autoscaler holds 56 spare browsers and BrowserPool holds 9" />
</a>

### [BrowserPool](https://browserpool.sharmajai.com) &nbsp;·&nbsp; live at browserpool.sharmajai.com

**Can predicting demand beat reacting to it?** AI agents and online tools run on real browsers in the
cloud, which take seconds to start. Too few spares and customers wait; too many and the money is wasted.
BrowserPool is a **machine learning infrastructure** project: an autoscaler that forecasts demand and
decides how many browsers to keep ready. In a locked final test on simulated demand, it cut avoidable cost
by **36.6%** on sudden surges (**6.3%** off the whole bill) against the best ordinary autoscaler. On smooth
demand it made almost no difference, and that is reported too.

<p>
  <a href="https://browserpool.sharmajai.com"><img src="https://img.shields.io/badge/Live%20site-browserpool.sharmajai.com-ff8146?style=flat-square&labelColor=121418" alt="Live site" /></a>
  &nbsp;
  <a href="https://browserpool.sharmajai.com/docs/index.html"><img src="https://img.shields.io/badge/Documentation-reports%20%26%20design-16324f?style=flat-square" alt="Documentation" /></a>
  &nbsp;
  <a href="https://github.com/jai0812/browserpool"><img src="https://img.shields.io/badge/Source-browserpool-30363d?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://browserpool.sharmajai.com/#how"><img src="assets/browserpool/system-design.png" alt="System design: demand, the forecaster, guard and autoscaler that run every 15 seconds, and the evidence they produce" /></a>
      <br/><sub><b>The system.</b> A forecaster, a safety guard and an autoscaler make one decision every 15 seconds.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://browserpool.sharmajai.com/#results"><img src="assets/browserpool/results.png" alt="Change in avoidable cost by demand pattern, from 36.6% lower on random surges to 4.7% higher on clustered bursts" /></a>
      <br/><sub><b>The results.</b> Where forecasting helped, where it didn't, and where it cost more.</sub>
    </td>
  </tr>
</table>

| | What I built |
| :--- | :--- |
| **Simulation** | An event-driven browser-pool simulator with exact cost tracking, checked against queueing theory and 48,000 random workloads |
| **Machine learning** | Demand forecasts 15 to 120 seconds ahead, retrained daily, with leakage tests and a fallback when a forecast can't be trusted |
| **Evaluation** | Equally tuned baselines, a written plan, ten locked seeds opened once, confidence intervals, and a check of 11 changed assumptions |
| **Product** | An interactive website, local API, Prometheus and Grafana dashboard, three reports and 341 automated tests |

<sub>Python · LightGBM · scikit-learn · FastAPI · Prometheus · Grafana · Playwright · JavaScript</sub>

<br/>

<a href="https://jobs.sharmajai.com">
  <img src="assets/job-portal/thumbnail.png" width="100%" alt="SharmaJai Job Portal: jobs from employers' own career sites, minutes after they're posted, shown on a split-flap departures board" />
</a>

### [SharmaJai Job Portal](https://jobs.sharmajai.com) &nbsp;·&nbsp; live at jobs.sharmajai.com

A free job portal I built and run for students and early-career job seekers. It reads **526 employers' own career sites** and **43 curated job lists** every 10 to 30 minutes, then shows what most job boards leave out: which employers have sponsored **H-1B visas** (USCIS data), which roles really are **entry level**, and which ones **start right away**. About **200,000 open jobs** across the US, India, Canada and 40+ countries.

<p>
  <a href="https://jobs.sharmajai.com"><img src="https://img.shields.io/badge/Live%20site-jobs.sharmajai.com-ffc629?style=flat-square&labelColor=121418" alt="Live site" /></a>
  &nbsp;
  <a href="https://jobs.sharmajai.com/docs"><img src="https://img.shields.io/badge/Documentation-architecture%20%26%20guide-16324f?style=flat-square" alt="Documentation" /></a>
  &nbsp;
  <a href="https://github.com/jai0812/job_portal"><img src="https://img.shields.io/badge/Source-job__portal-30363d?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a>
</p>

<a href="https://jobs.sharmajai.com">
  <img src="assets/job-portal/devices.png" width="100%" alt="The portal's home page on a laptop and a phone" />
</a>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jobs.sharmajai.com/jobs"><img src="assets/job-portal/job-list.jpg" alt="The job list filtered to Software Engineering, Early career and the last 24 hours" /></a>
      <br/><sub><b>The job list.</b> Filter about 150,000 US jobs down to entry-level software roles from the last day in three clicks.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://jobs.sharmajai.com/docs#architecture"><img src="assets/job-portal/architecture.png" alt="System architecture diagram" /></a>
      <br/><sub><b>The architecture.</b> Fetchers, a rule-based classifier, SQLite and prebuilt lists served from memory.</sub>
    </td>
  </tr>
</table>

| | What I built |
| :--- | :--- |
| **Data engineering** | Adapters for 12 hiring systems (Workday, Oracle, Greenhouse, Lever, Ashby…), GitHub job lists and Job Bank Canada, deduplicated into one store and refreshed all day |
| **Classification** | Rule-based tagging of experience level (0–2 years = early career), field, H-1B history matched to USCIS legal names, and immediate-start postings |
| **Performance** | Runs on a free 1 GB cloud server: streaming list builds in short-lived processes cut peak memory from ~500 MB to ~90 MB |
| **Product** | Public browsing, email sign-up, per-user application tracking and analytics, a startup radar, and full documentation with diagrams |

<sub>Python · FastAPI · SQLite · vanilla JavaScript · Oracle Cloud · Cloudflare Tunnel</sub>

<br/>

<a href="https://mbta.sharmajai.com">
  <img src="assets/boston-subway/social-preview.png" width="100%" alt="Boston Subway Replay: a live map of the Blue, Red and Green Lines with the headline 'Every train time is a guess. This shows how good the guess was.'" />
</a>

### [Boston Subway Replay](https://mbta.sharmajai.com) &nbsp;·&nbsp; live at mbta.sharmajai.com

**How much should you trust a train arrival time?** For every scheduled train on Boston's Blue, Red and
Green Lines, a machine-learning model predicts the night before not one arrival time but a **likely
range**, then checks it against when the train really arrived. That's **12.5 million scheduled arrivals**
over a year of public MBTA data. On four weeks the model never saw, the ranges caught **75–82%** of
trains against an 80% target. The Red Line model beat the historical baseline by a statistically clear
margin, and the Green Line loss is reported as measured.

<p>
  <a href="https://mbta.sharmajai.com"><img src="https://img.shields.io/badge/Live%20site-mbta.sharmajai.com-00843D?style=flat-square&labelColor=121418" alt="Live site" /></a>
  &nbsp;
  <a href="https://mbta.sharmajai.com/#/results"><img src="https://img.shields.io/badge/Results-per--line%20benchmark-DA291C?style=flat-square" alt="Results" /></a>
  &nbsp;
  <a href="https://github.com/jai0812/boston-transit-reliability"><img src="https://img.shields.io/badge/Source-boston--transit--reliability-30363d?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mbta.sharmajai.com/#/replay?line=Green"><img src="assets/boston-subway/replay-green.png" alt="Green Line replay at Kenmore: LED countdown with ranges, branch schematic and strip map with moving trains" /></a>
      <br/><sub><b>The replay.</b> A station sign and LED countdown that show ranges, with every Green Line train moving across the B, C, D and E branches.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://mbta.sharmajai.com/#/results?line=Red"><img src="assets/boston-subway/results.png" alt="Results page for the Red Line with the benchmark table" /></a>
      <br/><sub><b>The results.</b> Each line scored once on held-out weeks against a timetable and a historical baseline.</sub>
    </td>
  </tr>
</table>

| | What I built |
| :--- | :--- |
| **Data engineering** | Idempotent, checksummed ingestion of 370 days of MBTA LAMP records and 122 timetable versions; DuckDB SQL that rebuilds the scheduled roster (DST, 25:00 times) and left-joins 12.5M arrivals with every failure case reported |
| **Machine learning** | LightGBM quantile models (10th/50th/90th) per line, split-conformal calibration, time-ordered train/validation/calibration/test splits with leakage checks, and release criteria fixed before the test set was scored |
| **Evaluation** | MAE, pinball loss, coverage, interval width and interval score by line, branch, station and week, with day-level bootstrap confidence intervals |
| **Product** | A static React + MapLibre site with a plain-language home page, animated replay maps, a FastAPI read API, CI and auto-deploy to GitHub Pages |

<sub>Python · DuckDB · LightGBM · conformal prediction · FastAPI · React · TypeScript · MapLibre · GitHub Actions</sub>

## Where I Focus

| Field | My Focus |
| :--- | :--- |
| **Machine Learning** | Predictive modeling, feature engineering, model evaluation, and computer vision |
| **Data Science** | Exploratory analysis, statistical reasoning, visualization, and clear communication |
| **Data Engineering** | SQL, PySpark, data transformation, and cloud-based processing |
| **Finance & Analytics** | Exploring financial datasets, market trends, and decision-focused analysis |

## Research & Projects

**Machine Learning · Infrastructure**

BrowserPool: a predictive autoscaler for pools of single-use cloud browsers, compared with tuned ordinary autoscalers in simulation.

[Open the live site ↗](https://browserpool.sharmajai.com) &nbsp;·&nbsp; [Read the code and results ↗](https://github.com/jai0812/browserpool)

**Machine Learning · Transit · Uncertainty**

Boston Subway Replay: day-ahead arrival ranges for the Blue, Red and Green Lines, calibrated with conformal prediction and scored on 12.5M scheduled arrivals.

[Open the live site ↗](https://mbta.sharmajai.com) &nbsp;·&nbsp; [Read the code and results ↗](https://github.com/jai0812/boston-transit-reliability)

**Data Engineering · Product**

SharmaJai Job Portal: a live job portal that reads 526 employers' career sites every few minutes and adds H-1B sponsorship history for every US employer.

[Open the live site ↗](https://jobs.sharmajai.com) &nbsp;·&nbsp; [Read how it's built ↗](https://jobs.sharmajai.com/docs)

**Computer Vision · Healthcare**

Co-authored research on diabetic retinopathy diagnosis, combining deep CNN features with classical machine learning classifiers.

[Read the publication ↗](https://doi.org/10.14569/IJACSA.2025.0160827)

**Data · Models · Pipelines**

Building end-to-end projects that connect data preparation, analysis, and machine learning—with an emphasis on understandable results and reproducible workflows.

[Explore my repositories ↗](https://github.com/jai0812?tab=repositories)

**Finance · Market Data**

Exploring financial analysis through Bloomberg Terminal and Python, connecting market data with my interests in data science and engineering.

[View my portfolio ↗](https://sharmajai.com)

## Technical Toolkit

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Apache Spark" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />

</div>

<br/>

| Area | Tools & Technologies |
| :--- | :--- |
| **Programming** | Python, SQL, Scala, Bash |
| **ML & Computer Vision** | PyTorch, TensorFlow, Keras, scikit-learn, OpenCV |
| **Data Processing** | Pandas, NumPy, Spark, PySpark, dbt |
| **Analytics & Reporting** | Tableau, Power BI, Excel, Bloomberg Terminal |
| **Databases & Cloud** | PostgreSQL, AWS EC2 / S3 / EMR, GCP |
| **Development** | Git, GitHub Actions, Docker, Jupyter Notebook |

## Currently Exploring

- **ML:** Building and evaluating deep learning and computer vision models.
- **Data Engineering:** Processing larger datasets with PySpark and AWS.
- **Finance:** Applying Python and statistical analysis to financial data.

## GitHub Snapshot

<div align="center">

<img width="420" src="https://github-readme-stats.vercel.app/api?username=jai0812&show_icons=true&hide=issues,contribs&hide_rank=true&hide_border=true&theme=transparent&title_color=58a6ff&icon_color=58a6ff&text_color=8b949e" alt="Jai Sharma's GitHub statistics" />

</div>

---

<div align="center">

**Let’s turn interesting data into something useful.**

Open to opportunities and collaborations in ML, data science, data engineering, and financial analytics.

[sharmajai.com](https://sharmajai.com) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/jaisharma08122002/) &nbsp; · &nbsp; [Projects](https://github.com/jai0812?tab=repositories)

</div>

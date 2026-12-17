<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b3d91,100:2c9ab7&height=200&section=header&text=Hi,%20I'm%20Ioanna&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Data%20Scientist%20%2F%20Analyst%20%7C%20Python%20%C2%B7%20SQL%20%C2%B7%20Statistics&descAlignY=58&descSize=18&animation=fadeIn" alt="Header" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=800&color=2C9AB7&center=true&vCenter=true&width=620&lines=I+turn+messy+data+into+clear+business+answers;Credit+risk%3A+validating+a+PD+model+out-of-time;Who+to+keep%3A+churn+and+retention+on+H%26M+data;Funnels%2C+retention+and+pricing+with+SQL;Fraud+detection+with+XGBoost+on+6.3M+rows;Tableau+dashboards+on+public+health+and+air+quality" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ioanna-malli-a58ba5255/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/ioannamalli-hub?tab=repositories"><img src="https://img.shields.io/badge/Portfolio-Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="Projects" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Tallinn%2C%20Estonia-2C9AB7?style=for-the-badge" alt="Based in Tallinn, Estonia" />
</p>

---

## 👩‍💻 About me

- 🎓 **MSc Data Science (Distinction)** and **BSc Mathematics with Economics**, Loughborough University.
- 🚦 My MSc thesis, a **digital twin of traffic on Milos Island**, has been accepted for publication in Urban Informatics (Springer Nature).
- 🥡 **Ex-founder of Dish Up** (2025–26), a food-rescue marketplace in Tallinn from the Tehnopol Sprint programme. I built the app, ran the research and sales, and used data to guide our decisions.
- 🏅 Greek **national-team javelin thrower**. Sport taught me discipline; data taught me that things are rarely what they seem at first.
- 📊 I like questions with a business decision at the end: **who pays, when, why they leave, and what it costs**. I write findings for non-technical readers first.
- 🌱 Open to **Data Analyst and Data Scientist** roles (Tallinn, hybrid or remote).
- 🚀 Happy to help **early-stage startups make sense of their data**.

## 🧰 Tech stack

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" height="42" alt="Python" title="Python" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlite/sqlite-original.svg" height="42" alt="SQLite" title="SQLite" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pandas/pandas-original.svg" height="42" alt="pandas" title="pandas" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/matplotlib/matplotlib-original.svg" height="42" alt="matplotlib" title="matplotlib" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jupyter/jupyter-original.svg" height="42" alt="Jupyter" title="Jupyter" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/r/r-original.svg" height="42" alt="R" title="R" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rstudio/rstudio-original.svg" height="42" alt="RStudio" title="RStudio" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/scikitlearn/scikitlearn-original.svg" height="42" alt="scikit-learn" title="scikit-learn" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vscode/vscode-original.svg" height="42" alt="VS Code" title="VS Code" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" height="42" alt="Git" title="Git" />
</p>

![SQL](https://img.shields.io/badge/SQL-CTEs%20%C2%B7%20window%20functions-336791?style=flat-square&logo=databricks&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-imbalanced%20data-189FDD?style=flat-square) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square) ![PowerPoint](https://img.shields.io/badge/PowerPoint-B7472A?style=flat-square) ![Stats](https://img.shields.io/badge/Stats-χ²%20·%20logistic%20regression%20·%20A%2FB%20tests-6A5ACD?style=flat-square)

## 🚀 Featured projects

### 🏦 [Does the PD model still hold up? Credit risk model validation](https://github.com/ioannamalli-hub/credit-risk-validation)
**Python · pandas · statsmodels · scikit-learn**: built a probability-of-default model on **589K Lending Club loans** (2012–14), then validated it the way a bank's model validation team would, out-of-time on 2015: Gini, KS, Jeffreys calibration test, PSI, segment checks and a challenger model.

- Ranking held out-of-time (**Gini 0.37**), but the model underestimated 2015 defaults: **11.7%** predicted vs **14.9%** actual, failing calibration in **5 of 7** grades.
- PSI showed only the **interest rate** shifted: Lending Club cut prices within each grade while defaults rose.
- The rate alone did almost all the work (Gini 0.357 vs 0.366), so the model mostly repeated the lender's own pricing. Recommended removing it and recalibrating.

<a href="https://github.com/ioannamalli-hub/credit-risk-validation">
  <img src="https://raw.githubusercontent.com/ioannamalli-hub/credit-risk-validation/main/assets/banner_scissors.png" width="85%" alt="Prices went down, risk went up: credit risk model validation" />
</a>

### 🛍️ [Who should get H&M's retention budget?](https://github.com/ioannamalli-hub/hm-customer-segments)
**SQL (DuckDB) · Python · pandas · scikit-learn · Tableau**: RFM segmentation, cohort retention and a churn model on **2 years of real H&M purchases** (1.98M purchases from an 85K-customer sample), ending in a decision: who gets a retention offer, who gets early access, and who gets let go.

- **15%** of customers (Champions) bring in **44%** of revenue, and most valuable customers are **not** at risk.
- Only **2%** are high value *and* high risk (3.2% of revenue), so the retention offer budget should be **small and targeted**.
- Churn drops from **81%** (1 shopping trip) to **6%** (10+ trips) but barely moves with age (48–54%), so the real lever is the **2nd purchase**. Logistic regression chosen over boosting (AUC 0.83) because it explains *why*.

<a href="https://public.tableau.com/app/profile/ioanna.malli4218/viz/hm_budget/3_Whogetstheretentionbudget">
  <img src="https://raw.githubusercontent.com/ioannamalli-hub/hm-customer-segments/main/charts/dashboard3.png" width="85%" alt="H&M retention budget Tableau dashboard" />
</a>

▶ Live Tableau dashboards: [1. Who brings in the money?](https://public.tableau.com/app/profile/ioanna.malli4218/viz/hm_budget/1_Whobringsinthemoney) · [2. Do customers come back?](https://public.tableau.com/app/profile/ioanna.malli4218/viz/hm_budget/2_Docustomerscomeback) · [3. Who gets the retention budget?](https://public.tableau.com/app/profile/ioanna.malli4218/viz/hm_budget/3_Whogetstheretentionbudget)

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚗 <a href="https://github.com/ioannamalli-hub/ulez-air-quality">Did London's ULEZ actually work?</a></h3>
      <p><b>Python · pandas · Tableau</b></p>
      <p>10 years of hourly air pollution (<b>3.1M readings</b>, 24 sensors), each ULEZ phase compared with UK cities that have no clean air zone (<i>difference-in-differences</i>).</p>
      <ul>
        <li>Central London's NO₂ fell about <b>12 points more</b> than in the control cities after launch.</li>
        <li>The extra effect shrinks as the zone grows: <b>-5.9 pts</b> inner, <b>-2.7 pts</b> London-wide.</li>
        <li>PM₂.₅ shows <b>no consistent effect</b>: most tiny particles aren't from exhaust.</li>
      </ul>
      <a href="https://public.tableau.com/app/profile/ioanna.malli4218/viz/ULEZ_17961440187420/Dashboard1"><img src="https://raw.githubusercontent.com/ioannamalli-hub/ulez-air-quality/main/charts/dashboard.png" width="100%" alt="ULEZ Tableau dashboard" /></a>
      <p>▶ <a href="https://public.tableau.com/app/profile/ioanna.malli4218/viz/ULEZ_17961440187420/Dashboard1">Live Tableau dashboards</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>💉 <a href="https://github.com/ioannamalli-hub/covid-booster-impact">Do COVID boosters actually work?</a></h3>
      <p><b>Python · pandas · REST API · Tableau</b></p>
      <p>Every COVID jab in England (<b>125M+</b>, 2020 to 2025) lined up against hospital admissions, deaths and positivity, from 10 UKHSA data streams.</p>
      <ul>
        <li>Autumn 2024: admissions peaked <b>1 week</b> and deaths <b>2 weeks</b> after peak jabs, then stayed below average.</li>
        <li>2021: deaths fell from <b>31K to under 500</b> a month after the 1st and 2nd doses.</li>
        <li>The 2021 booster met <b>Omicron</b>, yet deaths peaked <b>6x lower</b> than in January 2021.</li>
      </ul>
      <a href="https://public.tableau.com/app/profile/ioanna.malli4218/viz/covid_boosters/3_Lag2021vs2024"><img src="https://raw.githubusercontent.com/ioannamalli-hub/covid-booster-impact/main/charts/dashboards/3_lag_2021_vs_2024.png" width="100%" alt="COVID booster Tableau dashboard" /></a>
      <p>▶ <a href="https://public.tableau.com/app/profile/ioanna.malli4218/viz/covid_boosters/1_Autumn2024booster">Live Tableau dashboards</a></p>
    </td>
  </tr>
</table>

### 🧳 [YourSweep: why travellers pay, when, and who goes annual](https://github.com/ioannamalli-hub/yoursweep-sql-portfolio)
**SQL · SQLite · Python · matplotlib**: funnel, retention and plan-choice analysis for a subscription travel safety app (7-day trial, monthly or annual). Built with CTEs, recursive CTEs, window functions and self-joins on app-store exports. *Public version runs on synthetic data with the same shape as the real exports.*

- Apple turns downloads into payers about **4x** better than Google Play, and most payers skip the free trial.
- About **half** of monthly payers renew each month; Apple users who cancel almost always do it on **day 0**.
- Annual is chosen at the start or never, and an annual customer is worth about **5x** a monthly one over 12 months.

<a href="https://github.com/ioannamalli-hub/yoursweep-sql-portfolio">
  <img src="https://raw.githubusercontent.com/ioannamalli-hub/yoursweep-sql-portfolio/main/figures/00_summary.png" width="85%" alt="YourSweep summary chart" />
</a>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🕵️ <a href="https://github.com/ioannamalli-hub/paysim-fraud-detection">PaySim fraud detection</a></h3>
      <p><b>Python · pandas · scikit-learn · XGBoost</b></p>
      <p>Fraud detection on <b>6.3M</b> mobile-money transactions (0.13% fraud).</p>
      <ul>
        <li>Caught a perfect 1.00 score as <b>leakage</b> and rebuilt on pre-payment features only.</li>
        <li>XGBoost catches <b>99%</b> of fraud vs <b>0.2%</b> for the bank's own rule.</li>
        <li>Alarm threshold chosen by <b>cost</b>, and checked on a time-based split (<b>97.5%</b> recall on later data).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🥡 <a href="https://github.com/ioannamalli-hub/dishup-survey-analysis">DishUp student demand</a></h3>
      <p><b>Python · pandas · statsmodels · Jupyter</b></p>
      <p>Survey analysis (280 students) for a Tallinn food-rescue app.</p>
      <ul>
        <li>A 35-point school gap in opt-in mostly came from <b>how students were recruited</b>, shown with a logistic regression.</li>
        <li>Revenue per 100 students peaks at <b>€5</b> a box.</li>
        <li>Designed a <b>€5 vs €6 A/B test</b>: break-even, sample size, run time and guardrails.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c9ab7,100:0b3d91&height=110&section=footer" alt="Footer" />
</p>

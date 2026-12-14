---
name: SIR-JS-001
tios_layer: Source Intelligence Report
domain: Job Seeker Intelligence
status: Verified line by line against the full 32 page paper (arXiv 2605.27371v1)
verified_on: 2026-12-08
license_of_paper: CC BY 4.0
tags: [hiring, ai-screening, monoculture, adverse-impact, job-search, compliance]
links: [[Job Seeker Doctrine]], [[Job Seeker Source Register]]
---

# SIR-JS-001: Algorithmic Monocultures in Hiring (FAccT 2026)

All numbers below come from the paper itself unless another source is named. Page references point to the arXiv PDF.

## 1. Citation

* Title: Algorithmic Monocultures in Hiring
* Authors: Rishi Bommasani (Stanford), Sarah H. Bana (Chapman), Kathleen A. Creel (Northeastern), Dan Jurafsky (Stanford), Percy Liang (Stanford). The first three contributed equally.
* Venue: The 2026 ACM Conference on Fairness, Accountability, and Transparency (FAccT 2026), June 25 to 28, 2026, Montreal. 32 pages. Peer reviewed.
* DOI: https://doi.org/10.1145/3805689.3812400
* Free PDF: https://arxiv.org/pdf/2605.27371 (v1, May 26, 2026)
* License: Creative Commons Attribution 4.0. Share and adapt with credit. The underlying data is not public.
* Oversight: IRB review and data risk assessment by the research institution (p. 20).

## 2. Core Question

Many employers screen applicants with algorithms from the same few vendors. Does that shared dependency cause (1) the same groups to face adverse impact and (2) the same individuals to be rejected everywhere they apply? (p. 1 to 2)

Definition: algorithmic monoculture is the state in which many decision makers rely on the same or similar algorithms. (p. 1)

Context cited by the authors: over 90% of U.S. employers rely on hiring algorithms to screen or rank applicants. As of May 2023, over 60% of the Fortune 100 and eight of the ten largest U.S. federal agencies used HireVue's algorithms. (p. 1)

## 3. How the Screen Works (p. 2 and 4)

1. Applicant applies to a position.
2. Applicant is sent to pymetrics to play 12 or 16 assessment games. 12 games are identical across all positions.
3. A per client model scores gameplay into a probability from 0 to 1. Below 0.5 is "do not recommend," above 0.5 is "recommend." On average 58.2% of applicants per position are recommended; 41.8% of applications are not.
4. Employer decides. Applicants not recommended are typically rejected without human review.

How the models are built: pymetrics runs 16 games measuring traits such as risk taking, processing speed, trust, altruism, and planning. Each client's classifier treats the gameplay of at least 50 current employees in that role as positive examples and random profiles from the pymetrics database as negative examples. Choosing which employees serve as positive examples is the main way the employer shapes the model. (p. 4)

Gameplay features are stored and reused if the applicant applies to another pymetrics position within 330 days. (p. 4)

## 4. Data (p. 2, 4 to 5, 25 to 26)

| Item | Value |
|---|---|
| Vendor | pymetrics (acquired August 2022; Fortune reports the owner is Harver) |
| Window | December 2018 to December 2022 |
| Applications | 4,197,168 |
| Applicants | 3,372,132 (1.24 applications each on average) |
| Positions | 1,746 (about 2,404 applications per position) |
| Employers | 156, average 11.2 positions each, about $225B cumulative annual revenue, 11 industries |
| Models | 555 total; 42 models used at more than one company; 142 employer pairs share at least one model |
| Repeat applicants | 84.16% applied once; over 500,000 applied more than once (about 1.2 million applications) |

Employer mix (share of applications): Professional Services 22.37%, Financial Services 17.11%, Manufacturing 10.53%, Technology 9.21%, other 40.79%. Account region: North America 55.26%, EMEA 25.00%, Asia Pacific 17.11%. Client revenue over $5B: 51.32%. Largest single occupation code: Hand Laborers and Material Movers, 12.67%.

Applicant demographics (self reported): only 40.2% reported race. Race: Asian 16.82%, White 14.23%, Black 3.57%, Hispanic/Latino 3.02%, other 2.55%, missing 59.83%. Gender: male 28.31%, female 19.47%, missing 51.97%. Country: U.S. 16.05%, India 6.56%, U.K. 3.26%, missing 54.39%. Most common city: London. Age and veteran status: not analyzed.

Independence: per the data use agreement, pymetrics could not edit, restrict, or veto the research. Its only right was a 30 day review to request removal of company confidential information. (p. 2, 20)

## 5. Method

* Adverse impact (p. 5 to 7): EEOC four fifths rule applied per position. Flag requires impact ratio below 0.8 AND a two sample pooled proportion z test of at least 1.96. Primary results apply Benjamini Hochberg correction (false discovery rate 0.05). Only positions with at least 30 applicants who self reported race.
* Systemic rejection (p. 8 to 9): applicant recommended by none of the positions they applied to.
* Independence baseline: each position's selection rate treated as independent; expected outcomes follow a Poisson binomial distribution. Compared with a chi square goodness of fit test.
* Simulation (p. 11 to 12): models are deterministic, so the authors scored a random sample of applicants against every applicable model.

## 6. Findings

### 6.1 Pooled, the vendor passes (p. 7)
Aggregate selection rates: Asian 53.30%, Black 52.50%, Hispanic/Latino 56.80%, White 58.30%. Every aggregate impact ratio exceeds 0.8. This matches pymetrics' own prior analysis.

The authors' analogy: if only men were recommended for doctor roles and only women for nurse roles, matching pooled rates would still hide a per position problem.

### 6.2 Position by position, adverse impact appears (p. 7; Table 5, p. 27)

| Group | Models flagged | Applications to flagged models | Applicants exposed | Shortfall (applications) |
|---|---|---|---|---|
| Black | 82 (10.62%) | 39,986 (25.87%) | 36,921 (30.70%) | 11,513 (7.45%) |
| Asian | 47 (5.32%) | 115,317 (14.74%) | 105,118 (18.53%) | 29,320 (3.75%) |
| Hispanic/Latino | 6 (0.80%) | 2,081 (1.56%) | 2,063 (2.03%) | 647 (0.48%) |
| White | 4 (0.46%) | 5,232 (0.82%) | 5,232 (1.09%) | 1,519 (0.24%) |
| Female | 17 (1.75%) | 4,825 (0.56%) | 4,736 (0.72%) | 1,218 (0.14%) |
| Male | 1 (0.10%) | 194 (0.02%) | 194 (0.02%) | 49 (0.00%) |

* Shortfall = additional applications that would have been recommended at the most selected group's rate. Black plus Asian = 40,833, the source of the "about 40,000" figure in press coverage.
* Concentration: 23.3% of positions account for 80% of application level adverse impact against Black applicants. (p. 7)
* Without the Benjamini Hochberg correction, 17.6% of positions show adverse impact against Black applicants (8.5% Asian). The authors note the uncorrected results may matter for enforcement. (Table 2, p. 6)
* Gender: very few positions meet both criteria for either gender. Race is the main signal. (p. 25)

Intersections (Table 5):

| Group | Models flagged | Applications to flagged models | Applicants exposed |
|---|---|---|---|
| Female Black | 56 (8.48%) | 43.84% | 50.78% |
| Male Black | 71 (9.67%) | 35.43% | 40.65% |
| Female Asian | 57 (6.70%) | 19.61% | 24.88% |
| Male Asian | 45 (5.23%) | 19.47% | 24.61% |

### 6.3 Occupation view (Table 2, p. 6)
Aggregating by occupation group hides most per position adverse impact, except Black and Asian applicants in Architecture and Engineering. There, the aggregate impact ratio is 0.646 for Black applicants and 0.790 for Asian applicants, and 25.0% of positions show adverse impact against Black applicants.

### 6.4 Authors expect an undercount (p. 8)
62.35% of applicants did not self report as one of the four racial groups studied, and positions with fewer than 30 self reporting applicants were excluded. The authors expect their results underestimate total adverse impact.

### 6.5 Same people rejected everywhere (p. 8 to 9, Fig. 2a)
* About 10% of applicants who applied to 4 positions received zero recommendations.
* 4% of applicants who applied to 10 positions were rejected from all of them.
* Observed systemic rejection exceeds the independence baseline at every application count (chi square 18,481, p below 0.001).
* Systemic rejection decays exponentially with more applications (R squared 0.984), but more slowly than chance predicts.
* Total monoculture (the same model at two employers) occurs but is rare, because few applicants hit the same model at different employers. Most of the effect comes from partial monoculture: different models built the same way on the same game features. (p. 8 to 9)

### 6.6 Control comparison (p. 9 to 11, Table 6)
Kline, Rose, Walters (2022) sent 83,000 synthetic resumes to 108 U.S. firms (subset of the Fortune 500, 15 million workers combined), Oct 2019 to Apr 2021. Observed systemic rejection matched the independence baseline (chi square 20.05, p = 0.69). Differences noted by the authors: Kline callback rates were 23 to 25% versus about 50% pymetrics pass rates; Kline covered entry level jobs only; pymetrics covered entry level through director roles and global hiring. Kline found 7% of positions discriminated against distinctively Black names (footnote 10).

### 6.7 Simulation (p. 11 to 12)
* 939 applicants scored against 495 models. No applicant was rejected by every model. The applicant with the fewest recommendations was still recommended by 52 models (11%).
* Realistic scenario: expanding each applicant's reachable models from an average of 1.23 to 145 ("connected set").
* Systemic rejection falls below 0.1% only at 25 applications, versus 10 under independence. Because a recommendation only puts the applicant in front of a recruiter, getting an interview takes even more.

## 7. Author Recommendations (p. 13 to 14)

1. Regulators and auditors should measure adverse impact per position. The authors say NYC Local Law 144 guidance appears to merge data across positions and employers.
2. Agencies should strengthen market surveillance. EEO-1 data is aggregated and cannot link outcomes across employers; systemic rejection may not track protected classes; market concentration alone will not measure it.
3. Agencies should monitor algorithmic monoculture. Beyond bias: resilience risk (if HireVue went down, hiring could stall at thousands of employers including federal agencies) and competition risk (competitors pooling data into the same vendor model).
4. Legislators should consider mandating researcher access to hiring algorithms, similar to the EU Digital Services Act.

Author guidance from the Stanford Digital Economy Lab Q&A (May 28, 2026), not the paper:
* Job seekers: apply widely across roles, industries, and locations; consider contract and adjacent work; build demonstrable proof such as projects and portfolios; use referrals and weak ties, which can bypass automated screening. More applications through the same vendor pipeline do not create new evaluations.
* Employers: measure what the screen does to each position's applicant pool; pass a random subset through and audit outcomes; require vendors to report adverse impact per model and per offering.

Policy context in the paper: Title VII; Executive Order 14281 (2025), "Restoring Equality of Opportunity and Meritocracy," which puts disparate impact liability under scrutiny; EU AI Act Annex III high risk designation; research on "null compliance" under NYC Local Law 144.

## 8. Limitations (p. 15)

* One vendor; game based screening may differ from resume screening.
* No measures of applicant quality or model validity. This affects the homogenization finding, not the adverse impact finding.
* Adverse impact can open an investigation but does not by itself prove illegal conduct. The authors cannot say whether a less discriminatory alternative existed.
* Unknown how each employer used the recommendations.
* The study itself may discourage vendors from sharing data in the future.
* Note: the paper has no separate conclusion section. It ends with these limitations.

## 9. Regulatory Update Since Publication (as of Dec 8, 2026)

* EU AI Act: the paper cites Aug 2, 2026. The Digital Omnibus on AI entered into force July 27, 2026 and moved stand alone high risk obligations, including hiring, to Dec 2, 2027. (DLA Piper)
* Mobley v. Workday (N.D. Cal., 3:23-cv-00770): ADEA collective conditionally certified May 2025; June 22, 2026 ruling kept California FEHA claims; Sept 15, 2026 plaintiffs moved for class status on age, sex, disability, and race claims. (Law360)

## 10. Do Not Claim

* Do not say the study proves bias in Workday, iCIMS, Taleo, HireVue, or LLM resume screeners. It studied one game based vendor.
* Do not say the study found bias against veterans or older workers. Neither was analyzed.
* Do not say pymetrics broke the law. Adverse impact is not a finding of illegality.
* Do not say 54% of applicants hid their race. The correct figure is 59.83% missing race.
* Do not mix the 10% (4 applications) and 4% (10 applications) figures.
* Do not present 39,986 (Black applications to flagged models) as the shortfall (11,513).
* Do not cite Aug 2, 2026 as the current EU AI Act hiring deadline.

## 11. Source Register

1. Full paper (CC BY 4.0). https://arxiv.org/abs/2605.27371
2. ACM record. https://doi.org/10.1145/3805689.3812400
3. Stanford HAI, May 26, 2026. https://hai.stanford.edu/news/ai-hiring-tools-can-yield-racial-bias-and-systemic-rejection
4. Stanford Digital Economy Lab Q&A, May 28, 2026. https://digitaleconomy.stanford.edu/news/qa-algorithmic-monoculture/
5. Fortune, May 26, 2026. https://fortune.com/2026/05/26/ai-hiring-algorithm-racial-disparities-pymetrics-stanford-study/
6. DLA Piper, Aug 10, 2026 update. https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act
7. Law360, Mobley v. Workday. https://www.law360.com/articles/2492344/workday-can-t-knock-calif-law-claims-out-of-ai-bias-suit

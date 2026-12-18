# btc-radiology-report-staging-local-lm

**Local Language Model–assisted extraction of staging variables from radiology reports of biliary tract cancer**

Imaging findings needed for staging are often blank in clinical registries. They are usually written in the
radiology report. We read diagnosis-time radiology reports with a local language model running on a hospital
computer, refined its output with physician-defined rules, and had a physician adjudicate reports with ambiguous
wording. This filled the missing items so that AJCC 8th edition clinical stage and resectability could be assigned
for a whole biliary tract cancer cohort. **Report text never left the hospital.**

This repository shares the results and synthetic examples. It is an invitation to collaborate (see below).

---

## What it does

```
Radiology report at diagnosis + primary site
        │
        ▼
Local language model (MedGemma 2, 26B, on a single local computer)
        │
        ▼
Rule-based refinement (physician coding rules, frozen before testing)
        │
        ▼
Physician adjudication of ambiguous reports
        │
        ▼
AJCC 8th edition clinical stage (I–II / III / IV)
and resectability (resectable / locally advanced / metastatic)
```

Primary sites: intrahepatic, perihilar, and distal cholangiocarcinoma, gallbladder cancer, and ampulla of Vater
cancer. Synthetic input and output: [`examples/synthetic_examples.md`](examples/synthetic_examples.md).

## Extracted items (20)

| Group | Items |
|---|---|
| Lymph nodes and metastasis | regional lymph nodes; distant metastasis |
| Arteries | celiac, common hepatic, proper hepatic, right hepatic, left hepatic, superior mesenteric |
| Veins | main portal, right portal, left portal, superior mesenteric |
| Perihilar | Bismuth type; right and left second-order confluence |
| Intrahepatic | tumor number; bilobar involvement |
| Gallbladder | liver invasion; adjacent organs; serosal perforation |

## Results

Item-level agreement with physician review. The rules were developed on the development set and frozen before
the test set was scored once.

| Set | Reports | Items | Agreement |
|---|---|---|---|
| Development | 349 | 3,431 | 97.3% |
| Test | 100 | 1,020 | 96.1% |

- In the test set, stage and resectability did not differ from those derived from physician review.
- Agreement by item: [`results/agreement_by_item.csv`](results/agreement_by_item.csv).
- With other local models (Gemma 3 12B, Gemma 4 26B) under the same procedure, test agreement was 96.0–96.1%.

## What is shared, and what is not

| Shared | Not shared |
|---|---|
| Aggregate results | Patient reports |
| Synthetic examples written from scratch | Physician answer sets |
| | Coding rule book and rule code |
| | Extraction code and model instruction |

**Code availability:** the code will be shared upon reasonable request with the approval of all co-authors.

## Collaborate with us

The rules were built on the reporting style of one institution. Whether this approach holds in other hospitals,
other languages, and other cancers is the next question, and we would like to answer it together.

- **Multi-institution validation.** The pipeline runs inside your hospital on a local computer; reports do not
  leave your institution. We work with your physicians to adapt the rules to your reporting style and to measure
  agreement on your data.
- **Registry completion.** If your biliary tract or pancreatic cancer registry has missing imaging or staging
  fields, we can help fill them from radiology reports under physician review.
- **Other cancers and other reports.** Extension to pancreatic cancer and to pathology reports.

To discuss a collaboration, please contact **drkangim@naver.com** or open an issue in this repository.

## Limitations

- Single institution; rules reflect one reporting style.
- Agreement was measured against physicians of the same institution.
- This is a research tool for chart abstraction. It is not a diagnostic device and does not replace physician
  judgement.

## Citation

Manuscript in preparation. Citation details will be added after publication.

## Ethics

The study was approved by the Institutional Review Board of Severance Hospital, Yonsei University Health System,
with a waiver of informed consent for the retrospective component.

<!-- written by generator/build_docs.py: change the text and the review areas there, not in this file -->
# Review guide

This dataset gives the CTCAE grade a correct program should assign to each of 1,057 synthetic laboratory
results, under CTCAE v5.0 and v6.0. We ask reviewers to check those expected grades against the two CTCAE documents,
one clinical area at a time. You do not need to run any code or to have a GitHub account.

## For clinical reviewers

Oncologists, drug safety physicians and laboratory medicine specialists: pick one area, go through its records and
tell us where you would grade differently.

### 1. Pick an area

| Area | Tests, with the LBTESTCD code to filter on | Records | Of which CORE and BASELINE |
|---|---|---|---|
| Liver | Alanine Aminotransferase (ALT); Aspartate Aminotransferase (AST); Alkaline Phosphatase (ALP); Bilirubin (BILI); Gamma Glutamyl Transferase (GGT); Albumin (ALB) | 259 | 239 |
| Kidney | Creatinine (CREAT); Creatinine Clearance (CREATCLR); Glomerular Filtration Rate (GFR); GFR from Creatinine Adjusted for BSA (GFRBSCRT); Protein Excretion Rate (PROTEXR); Urea (UREA) | 139 | 127 |
| Hematology | Hemoglobin (HGB); Leukocytes (WBC); Neutrophils (NEUT); Lymphocytes (LYM); Eosinophils (EOS); Platelets (PLAT); CD4 Lymphocytes (CD4); Methemoglobin/Total Hemoglobin (HGBMHGB); Haptoglobin (HAPTOG) | 213 | 173 |
| Coagulation | Activated Partial Thromboplastin Time (APTT); Prothrombin Intl. Normalized Ratio (INR); Fibrinogen (FIBRINO) | 86 | 80 |
| Electrolytes and minerals | Sodium (SODIUM); Potassium (K); Calcium Corrected (CACR); Calcium, Ionized (CAION); Magnesium (MG); Phosphate (PHOS); Bicarbonate (BICARB) | 179 | 151 |
| Glucose and lipids | Glucose (GLUC); Cholesterol (CHOL); HDL Cholesterol (HDL); LDL Cholesterol (LDL); Triglycerides (TRIG) | 113 | 96 |
| Enzymes and other chemistry | Amylase (AMYLASE); Lipase (LIPASET); Creatine Kinase (CK); Lactate Dehydrogenase (LDH); Troponin I (TROPONI); Troponin T (TROPONT); Urate (URATE); 25-Hydroxyvit D2 + 25-Hydroxyvit D3 (VTD2D3IT) | 68 | 68 |

The records of the modules CORE and BASELINE carry the clinical content: every CTCAE threshold of both versions,
with a record exactly at the threshold, one reporting step above and one below, for a subject with a normal baseline
(CORE) and for subjects with an abnormal baseline or none (BASELINE). The other modules (MISSING, NOTDONE, UNITS,
CATEGORY) test how a program handles missing results, other units and other specimens. Review them if you wish.

### 2. Open the records

Download [data/records.csv](../data/records.csv) and open it in a spreadsheet program. Filter the column LBTESTCD
to the tests of your area and the column MODULE to CORE and BASELINE. One row is one laboratory result. The columns
to read:

| Column | What it holds |
|---|---|
| LBTEST, LBSPEC | the test and the specimen |
| VAL, UNIT, LLN, ULN | the result, its unit and its normal range |
| BASE_VAL, BASE_LLN, BASE_ULN | the baseline result of the subject and its normal range; BASELINE_FLAG = Y marks the baseline record itself |
| DESCRIPTION | where the value sits, for example "exactly ULN (145)" or "1 step below baseline (80)" |
| EXP_GRADE_LOW_V5, EXP_TERM_LOW_V5 | the expected CTCAE v5.0 grade and term for a low result (for sodium: Hyponatremia) |
| EXP_GRADE_HIGH_V5, EXP_TERM_HIGH_V5 | the same for a high result (for sodium: Hypernatremia) |
| EXP_GRADE_LOW_V6, EXP_TERM_LOW_V6, EXP_GRADE_HIGH_V6, EXP_TERM_HIGH_V6 | the same under CTCAE v6.0 |
| CONVENTIONS | the readings of the CTCAE wording that the expected grade relies on, if any (step 4) |

### 3. Check each record against CTCAE

Work out the grade of the result from CTCAE v5.0 (NCI, published 27-Nov-2017) and from CTCAE v6.0 (NCI, published
22-Jul-2025; PDF dated 20-Jan-2026), and compare it with the expected grade. The EXP_TERM columns give the CTCAE term
to look up. For the exact grade cells behind a record, take the codes in its RULE_IDS column to
[data/criteria.csv](../data/criteria.csv), which quotes each cell (WORDING) with the page of the CTCAE document
(SOURCE_PAGE).

How to read the expected grades:

- Grade 0 means the result meets no grade of that term.
- A blank grade next to a term means no grade can be given, for example because the normal range is missing.
- A blank grade with a blank term means CTCAE has no laboratory criterion for that test in that direction and
  version.
- The expected grades run from 0 to 4. Grade 5 (death) is never derived from a laboratory result.
- The normal ranges are example adult ranges from public sources, listed at the end of the README. You are checking
  the grade given the range.

### 4. Where the CTCAE wording leaves room

A laboratory result does not say whether the patient had symptoms, was treated or was fasting, and some CTCAE cells
can be read in more than one way. In those cases the dataset follows one reading. The record names it in the
CONVENTIONS column, and [conventions.md](conventions.md) gives the CTCAE wording, the reading the dataset follows and
the alternative under that name. If you disagree with a reading, tell us once and name the convention. There is no
need to list its records.

## For statistical programmers

Run your grading program against the dataset as the README describes, and tell us which records disagree with it
and why. A disagreement is either a bug in the program, a different reading of the wording (then it belongs to one
of the conventions in [conventions.md](conventions.md)), or an error in the dataset.

## How to respond

Tell us which area and which CTCAE version you checked, and for every record you would grade differently: its
RECORD_ID, the grade you expect and the CTCAE wording that decides it. If you checked an area and would change
nothing, tell us that too.

Open an issue on the repository, one per finding. To dispute a specific expected grade, use the "Dispute an
expectation" issue template, which asks for the record and the CTCAE wording. Replies by message to the person who
invited you are welcome too.

Reviewers who agree to be named are listed in the Acknowledgements of the README, with the area they reviewed.
Nobody is named without their consent.

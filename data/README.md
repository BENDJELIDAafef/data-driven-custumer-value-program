## Dataset Origin

This project uses the public **Cell2Cell Telecom Customer Churn Dataset**, consisting of two files: `Record.csv` and `Client.csv`.

Originally associated with the Teradata Center for Customer Relationship Management at Duke University, the dataset has been widely used for research and practical applications in telecommunications customer analytics and churn prediction.

**Dataset Overview:**

- **Total customers:** 100,000 (`Customer_ID` ranging from `1000001` to `1100000`).
- **Total features:** 100 variables after merging the two datasets on `Customer_ID` (51 columns in `Record.csv` and 50 columns in `Client.csv`, including the shared identifier).
- **Target variable:** `churn`, a binary indicator:
  - `1` = Customer churned.
  - `0` = Customer retained.
- **Churn distribution:**
  - Churned customers: 49,562 (49.56%).
  - Retained customers: 50,438 (50.44%).

> **Methodological Consideration — Sampling & Probability Calibration**
>
> The observed churn rate of approximately 50% is considerably higher than the natural churn rate generally expected in a real-world mobile telecommunications customer base. The dataset's sampling design and representativeness should therefore be carefully considered. In particular, predicted probabilities should not automatically be interpreted as real-world churn probabilities. Probability calibration and appropriate sampling assumptions must be considered before any economic simulation or operational application.

---

## 2. Data Architecture

### `Record.csv` — 100,000 rows × 51 columns

Contains monthly customer activity, billing information, service quality indicators, customer tenure, and the churn target.

**Main feature groups:**

- **Revenue & Overages:** `rev_Mean`, `totmrc_Mean`, `da_Mean`, `ovrmou_Mean`, `ovrrev_Mean`, `vceovr_Mean`, `datovr_Mean`, `roam_Mean`, `change_rev`.

- **Usage Volume & Behavioral Changes:** `mou_Mean`, `change_mou`, `plcd_vce_Mean`, `plcd_dat_Mean`, `recv_vce_Mean`, `recv_sms_Mean`, `comp_vce_Mean`, `comp_dat_Mean`, and usage metrics across different contexts (`mou_cvce_Mean`, `mou_cdat_Mean`, `mou_rvce_Mean`, `peak_vce_Mean`, `opk_vce_Mean`, etc.).

- **Quality of Experience (QoE) & Customer Support:** `drop_vce_Mean`, `drop_dat_Mean`, `blck_vce_Mean`, `blck_dat_Mean`, `drop_blk_Mean`, `unan_vce_Mean`, `unan_dat_Mean`, `attempt_Mean`, `complete_Mean`, `custcare_Mean`, `ccrndmou_Mean`, `cc_mou_Mean`.

- **Target, Tenure & Identifier:** `churn`, `months`, `Customer_ID`.

### `Client.csv` — 100,000 rows × 50 columns

Contains subscription characteristics, cumulative customer history, mobile device information, and demographic/household attributes.

**Main feature groups:**

- **Account Information & Historical Activity:** `uniqsubs`, `actvsubs`, `new_cell`, `crclscod`, `asl_flag`, `totcalls`, `totmou`, `totrev`, `adjrev`, `adjmou`, `adjqty`, `avgrev`, `avgmou`, `avgqty`, `avg3mou`, `avg3qty`, `avg3rev`, `avg6mou`, `avg6qty`, `avg6rev`.

- **Mobile Devices & Equipment:** `dualband`, `refurb_new`, `hnd_price`, `phones`, `models`, `hnd_webcap`, `eqpdays`.

- **Demographic, Household & Geographic Attributes:** `prizm_social_one`, `area`, `truck`, `rv`, `ownrent`, `lor`, `dwlltype`, `marital`, `adults`, `infobase`, `income`, `numbcars`, `HHstatin`, `dwllsize`, `forgntvl`, `ethnic`, `kid0_2`, `kid3_5`, `kid6_10`, `kid11_15`, `kid16_17`, `creditcd`, `Customer_ID`.

---

## 3. Data Quality Assessment & Methodological Considerations

Several data characteristics require attention before building reliable predictive models.

### Missing Values

- **Record.csv:** Missing values are present in behavioral change variables (`change_mou`, `change_rev`: 891 missing values) and selected financial and usage variables (`rev_Mean`, `mou_Mean`, `totmrc_Mean`, `ovrrev_Mean`, etc.: 357 missing values).
- **Client.csv:** Demographic and household variables exhibit substantially higher missingness. Examples include:
  - `numbcars`: 49,366 missing values.
  - `dwllsize`: 38,308.
  - `HHstatin`: 37,923.
  - `ownrent`: 33,706.
  - `income`: 25,436.
potential anomalies, including negative values in variables such as `eqpdays`, must also be investigated to distinguish data errors from meaningful business-specific values.

### Data Leakage Prevention

To ensure reliable model evaluation:

- Imputation, encoding, and scaling transformations must be fitted exclusively on training data.
- Preprocessing operations should be integrated into cross-validation pipelines.
- Feature availability must be checked against the prediction point to prevent temporal leakage.
- Evaluation procedures should preserve the distinction between historical information and information that would only become available after customer churn.

---

## References

The project uses the public Cell2Cell telecommunications customer churn dataset.

The original research context is associated with the Teradata Center for Customer Relationship Management at Duke University.

Dataset access and licensing information should be verified through the original distribution source before redistribution.

---

*This project is developed for educational, analytical, and research purposes. Its findings should not be interpreted as direct evidence of causal relationships or as validated operational retention policies.*

# Data Analysis Checklist

## Frame
- Write the question and the decision it supports.
- Define each metric, including unit, time window and denominator.

## Inspect
- Keep the raw data unchanged; clean with a script.
- Check row counts, column types and ranges.
- Learn how and when the data was collected, and who is missing.

## Clean
- Standardize dates, time zones, units, encodings and category labels.
- Remove duplicates using a defined key.
- Decide how to treat missing values and record why. Missing is not zero.
- Investigate outliers before removing them.

## Edge cases
- [ ] Empty input or a single row.
- [ ] Division by zero.
- [ ] Negative or impossible values.
- [ ] Joins that multiply or drop rows.
- [ ] Partial periods, leap days and daylight saving changes.

## Analyze
- Plot distributions before averaging.
- Report median and spread for skewed data.
- Check important results within subgroups.
- Give sample sizes and uncertainty.

## Avoid bias
- Write the hypothesis before looking at results.
- Watch for selection and survivorship bias.
- Consider confounders; correlation alone does not show cause.
- Do not keep slicing until something looks significant.
- Do not split train and test data in ways that leak the answer.

## Report
- State the answer, confidence and limitations.
- Label axes and units; start bar charts at zero.
- Make the work reproducible.
- Protect personal data.

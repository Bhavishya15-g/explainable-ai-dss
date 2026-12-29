# Dashboard integration test results

Date: 26 December 2026  
Snapshot: Avilakumar/XAI-MarketingDSS main, commit 675c29d.

```text
$ python -m pytest -q tests/test_app_integration.py
.................                                                        [100%]
17 passed, 85 warnings in 3.37s
```

All test cases passed in Python 3.12 with Streamlit 1.69.0, Plotly 7.3.0, pandas 3.1.2, NumPy 2.5.5 and scikit-learn 1.8.0. Warnings were a joblib/NumPy deprecation in loading the temporary test pipeline; no test failed. The final model integration must be retested with the actual team model and its training dependency versions.

- Real data: checked Avila's cleaned CSV and all six dashboard pages.
- Synthetic isolated fixture: tested pipeline/metadata consistency, individual explanation, PCA, ranking and all six pages. No fixture output is included in the repository overlay.
- Adapter testing: invoked mock implementations of the proposed Manideep XAI and decision interfaces to confirm routing and output validation. These are not Manideep's actual modules.
- Browser screenshot capture: could not complete because executable was missing and browser download was unavailable. See SCREENSHOT_CHECKLIST.md for local screenshots.

No changes have been pushed to the remote GitHub repository. The archive is a dashboard-only overlay for Bhavishya's branch.

# Manual QA Testing: eSewa Mobile App (Login Module)

## Objective
To perform functional, negative, security, and UI/UX testing on the login module of the eSewa mobile application and document findings.

## Scope
- Valid and invalid credential testing.
- Field validation (blank fields, invalid ID format).
- Security & UI behavior (MPIN masking, show/hide toggle, account lockout).
- Network failure handling (offline mode).

## Artifacts
- `Test cases-eSewa.xlsx`: 10 manual test cases covering functional, negative, UI, and security scenarios.
- `Bug-report-eSewa-testcases.pdf`: Detailed bug report for invalid ID format handling (BUG-001).

## Summary of Results
- **Total Test Cases:** 10
- **Passed:** 9
- **Failed:** 1 (TC-06)
- **Bug Found (BUG-001):** When an incomplete eSewa ID (e.g., `0033`) is entered, the app blocks login but displays an inline error `"Invalid eSewa ID"` instead of the required pop-up alert: *"Please enter a valid 10-digit eSewa ID"*. The inline message also fails to specify the 10-digit format requirement.

## Note on Validation Behavior
- Empty field validation (TC-04, TC-05) uses inline red `"Required"` text upon tapping Login and correctly blocks navigation. Marked Pass as this is the intended click-to-validate UX.
- Format validation (TC-06) was expected to trigger a pop-up per requirements, but used inline text instead, hence logged as Fail.

## Tools Used
Manual Testing, Microsoft Excel / Google Sheets.

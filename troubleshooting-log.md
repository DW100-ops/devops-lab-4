# Lab 4 - Troubleshooting Log

## Issue 1 - YAML Indentation
- Symptom: Invalid workflow YAML.
- Root Cause: Incorrect indentation.
- Fix: Corrected indentation of Say done step.
- Verification: Workflow parsed successfully.

## Issue 2 - Runner Configuration
- Symptom: Job waiting for runner.
- Root Cause: Incorrect runner label.
- Fix: Changed ubuntu-lastest to ubuntu-latest.
- Verification: Job started successfully.

## Issue 3 - Missing Checkout
- Symptom: Repository files unavailable.
- Root Cause: Missing checkout action.
- Fix: Added actions/checkout@v5.
- Verification: Repository files available.

## Issue 4 - Incorrect Test Filename
- Symptom: Python test file not found.
- Root Cause: Used test_ap.py instead of test_app.py.
- Fix: Corrected filename.
- Verification: Python tests executed successfully.

# Test Reporting

## Playwright HTML Report

View the latest HTML report after a test run:

```bash
npx playwright show-report
```

## Allure Report

Generate an Allure report from the configured results directory:

```bash
npx allure generate allure-results --clean -o allure-report
npx allure open allure-report
```

These commands require the appropriate Allure tooling and configured results output.

## Failure Investigation

When a test fails:

1. Review the failed assertion and error message.
2. Inspect the relevant locator and page-object method.
3. Review available screenshots, traces, and logs.
4. Re-run the affected test after fixing the issue.

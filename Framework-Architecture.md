# Framework Architecture

## Design Pattern

The framework uses the **Page Object Model (POM)** to separate page-specific locators and actions from test scenarios.

## Main Components
Tests:-Define test scenarios and validate expected behavior.
Page Objects:-Encapsulate locators and reusable page actions.
Fixtures:-Provide shared test setup and page-object instances, where configured.
Configuration:-Controls browser settings and test execution.
Reporting:-Provides test execution results through configured Playwright and Allure reports.

## Typical Test Flow

1. Navigate to the application.
2. Search for a product.
3. Open product details.
4. Add the product to the shopping cart.
5. Verify cart details and expected results.

## Benefits

* Better code reusability
* Easier maintenance
* Clear separation of test logic and UI interactions
* Improved readability

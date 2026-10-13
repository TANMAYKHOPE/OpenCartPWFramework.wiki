**# # Installation and Setup**

## Prerequisites

* Node.js and npm
* Git
* Access to a running OpenCart application

## Clone the Repository

```bash
git clone https://github.com/TANMAYKHOPE/OpenCartPWFramework.git
cd OpenCartPWFramework
```

## Install Dependencies

```bash
npm install
npx playwright install
```

## Configuration

Review `playwright.config.ts` and the files under `config/` to configure the application URL and test execution settings.

## Run Tests

```bash
npx playwright test
```

**Note:** Ensure the application URL and required configuration match your test environment.

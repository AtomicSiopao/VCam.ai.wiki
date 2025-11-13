# Mochawesome Integration
## Step 1: Install Mochawesome via `pnpm`
```
pnpm add -D mochawesome mochawesome-merge mochawesome-report-generator
```
These will handle:

 - mochawesome → generates .json and .html reports for each test run.
 - mochawesome-merge → combines all the .json reports (useful for parallel runs).
 - mochawesome-report-generator → turns that merged file into a clean, shareable HTML report.

## Step 2: Configure Cypress to use Mochawesome
1. Open cypress.config.js or cypress.config.ts (Typescript) and add the reporter settings
```
const { defineConfig } = require("cypress");

module.exports = defineConfig({
  reporter: "mochawesome",
  reporterOptions: {
    reportDir: "cypress/reports",     // where reports are saved
    overwrite: false,
    html: false,
    json: true,
  },
  e2e: {
    setupNodeEvents(on, config) {
      // you can add custom tasks or plugins here later if needed
      return config;
    },
  },
});
```

## Step 3: Add a script to merge and generate the final report
```
"scripts": {
  "test": "cypress run",
  "merge-reports": "npx mochawesome-merge cypress/reports/*.json > cypress/reports/report.json",
  "generate-report": "marge cypress/reports/report.json -f final-report -o cypress/reports/html",
  "report": "pnpm run merge-reports && pnpm run generate-report"
}
```
Workflow:
So your workflow becomes:

1. Run tests → pnpm test
2. Merge + generate the final HTML report → pnpm report

## Step 4: [Optional] Auto-generate after test run
```
"scripts": {
  "test": "cypress run && pnpm run report"
}
```
# automation-project-1: Playwright tests

Exported from FlowTest 0.1.0. These are plain Playwright tests: they run without FlowTest.

## Run them

```sh
npm install
npx playwright install chromium
cp .env.example .env   # then fill in the values
npm test
```

## Settings

- `BASE_URL` is the address of the site under test. If you leave it out, tests use https://automationexercise.com/.
- This project has no secret variables.

## What is in here

- `tests/landing-page-testcase.spec.ts`
- `tests/test434.spec.ts`
- `tests/my-1st-suite/smoke-1.spec.ts`
- `tests/my-1st-suite/recording-of-flowtest-flowgenius-tech.spec.ts`
- `tests/my-1st-suite/smoke-2.spec.ts`
- `tests/orangehrm-demo/admin-can-sign-in-to-orangehrm.spec.ts`
- `support/` holds shared settings and reusable test groups.

Every step has a plain-language comment above it. To change a test, edit it in FlowTest and export again; editing these files by hand is not synced back.

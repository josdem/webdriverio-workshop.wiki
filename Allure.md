## Description

These are the steps to integrate Allure reports

- Install Allure with `npm install @wdio/allure-reporter --save-dev`
- Add desired configuration: https://webdriver.io/docs/allure-reporter/
- Install Allure command line: https://www.npmjs.com/package/allure-commandline
- Generate and open report: `allure generate [allure_output_dir] && allure open`

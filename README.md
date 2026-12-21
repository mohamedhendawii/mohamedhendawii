# Mohamed Hendawy

**System & Software Quality Assurance Engineer** · Web · API · Android

I turn manual test cases into automated checks in Java. My projects follow a shopper from sign-in to checkout, test how APIs handle missing or invalid data, and show how a mobile app hands off to an embedded browser.

## Selected projects

| Project | What I tested | Evidence |
| --- | --- | --- |
| [Android · Swag Labs](https://github.com/mohamedhendawii/Appium-Mobile-Automation) | Drag products into the cart, swipe to remove an item, verify tax and total, then complete a separate checkout in a WebView. | [6/6 passed · TestNG](https://github.com/mohamedhendawii/Appium-Mobile-Automation/blob/main/docs/testng-6-passed.png) · [Video Demo](https://github.com/mohamedhendawii/Appium-Mobile-Automation#test-execution-demo) |
| [Web · Automation Exercise](https://github.com/mohamedhendawii/Selenium-TestNG-UI-Automation) | Automate account registration, product search, cart updates and checkout with Selenium WebDriver. | [26/26 passed · Allure](https://github.com/mohamedhendawii/Selenium-TestNG-UI-Automation/blob/main/docs/allure-overview.png) |
| [API · Automation Exercise](https://github.com/mohamedhendawii/REST-Assured-API-Automation) | Check catalog and login responses, including a missing password. Run account changes separately with an explicit opt-in. | [15/15 passed · Run summary](https://github.com/mohamedhendawii/REST-Assured-API-Automation#readme) |
| [Manual · Jira & Zephyr](https://github.com/mohamedhendawii/Manual-Testing-Jira-Zephyr) | Execute 26 shopping scenarios manually and track their results in Zephyr. | [Test cases](https://github.com/mohamedhendawii/Manual-Testing-Jira-Zephyr/blob/main/test-cases/cases.md) · [Execution report](https://github.com/mohamedhendawii/Manual-Testing-Jira-Zephyr/blob/main/evidence/zephyr-summary.png) |
| [API · Campus Lost & Found](https://github.com/mohamedhendawii/Campus-Lost-And-Found-API-Testing) | Automate API checks for a campus lost-and-found service with REST Assured and TestNG. | [Project files](https://github.com/mohamedhendawii/Campus-Lost-And-Found-API-Testing) |

## How I investigate failures

In a checkout test, Selenium opened the cart URL but found no products or checkout button. The browser screenshot showed a server overload message. That explained why the elements were missing and helped me avoid changing the cart selectors. I use screenshots, page source and test reports to work out what happened before changing a test.

## Tools

- **Web and mobile** · Selenium WebDriver, Appium, UiAutomator2, ChromeDriver, Page Object Model
- **API testing** · REST Assured, Postman
- **Execution and reporting** · Java, TestNG, Maven, Allure, Jira, Zephyr

[LinkedIn](https://www.linkedin.com/in/mohamed-hendawy-6861b3397/) · [Email me](mailto:mohamedhendawii007@gmail.com) · [Browse my repositories](https://github.com/mohamedhendawii?tab=repositories)

# The Tests layer

## JUnit vs. TestNG
`selenium-tinafw` is compatible both with [JUnit](http://junit.org) and [TestNG](http://testng.org).

JUnit is recommended, though, as officially supported.
As a side note, JUnit was chosen over TestNG for the elegant flexibility it provides (e.g. see [Rules](https://github.com/junit-team/junit/wiki/Rules)).

If you do choose JUnit, by extending
[JunitWebTest](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/JunitWebTest.java), you get the following features for free:

- HTML reports with embedded screenshots for each failing test, thanks to
  [HtmlReporter](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/rules/HtmlReporter.java)
- the ability to run each test on many different browsers (or just one)
  by simply setting the property `tinafw.browsers = chrome, firefox`
- the ability to retry a failed test for a given number of times (configurable).
  See [TestRetrier](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/rules/TestRetrier.java)
- an automatic mechanism for closing browsers as soon as a test finishes,
  as well as the option to disable such a mechanism by setting a property.
  See [BrowserManager](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/rules/BrowserManager.java)


## Writing web tests with JUnit

1. Extend [JunitWebTest](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/JunitWebTest.java).

2. Initialize the JUnit rules provided. For each user involved in a test:

   - set the type of the browser to open: `user.withBrowserType(browserType)`
   - register the browser to BrowserManager: `browserManager.registerBrowsers(browserType)`
   - pass the browser to HtmlReporter: `htmlReporter.setBrowser(browserType)`

   You may define all of these steps in a fixture, aka a `@Before` method.

See [SampleWebTest](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/sample/tests/SampleWebTest.java) for a concrete example.

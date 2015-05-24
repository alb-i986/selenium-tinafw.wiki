In this tutorial, we'll show you how to build your own Selenium test suite by leveraging selenium-tinafw.

# Setup
Thanks to [selenium-tinafw-archetype](https://github.com/alb-i986/selenium-tinafw-archetype), it is very easy to get started.

```
mvn archetype:generate -Dfilter=me.alb-i986.selenium:selenium-tinafw-archetype
```

This provides you with a skeleton project, ready to be customised to suit your own SUT.

Please see also the [README of selenium-tinafw-archetype](https://github.com/alb-i986/selenium-tinafw-archetype).

# Configuration
Two config files, required by the framework, are provided:

- `src/test/resources/config.default.properties`
- `src/test/resources/config.custom.properties`

The properties contained in `config.custom.properties` will override the ones in `config.default.properties`.
Therefore `config.default.properties` should be added to your VCS, while `config.custom.properties` shouldn't.

A couple of properties that you may want to amend are:

- `tinafw.base_url`: the base URL of the SUT
- `tinafw.browsers`: the list of browsers that the tests need to be run on


# Customisations
Now it's time to start writing the code specific to your own SUT: page objects, tasks, tests.

For a start, please see:
 - the sample provided in the [package _sample_](https://github.com/alb-i986/selenium-tinafw/tree/master/src/main/java/me/alb_i986/selenium/tinafw/sample/), containing a small but full working example of use

Javadocs can be found at [http://alb-i986.github.io/selenium-tinafw/javadoc/](http://alb-i986.github.io/selenium-tinafw/javadoc/)


## Page objects
When developing page objects, try to design them with a
[fluent interface](http://martinfowler.com/bliki/FluentInterface.html)
in mind, as much as possible.

For example, say you have a form with a submit button.
After you click submit, a dialog pops up asking the user to confirm.

```
submitBtn.click() // after submitting, a confirmation dialog will pop up
new ConfirmDialog(driver, this) // the constructor implicitly waits until the page object is displayed
  .confirm() // click the 'yes' button 
;
```

```
public class ConfirmDialog extends BaseWebPage {

  @FindBy(id = "confirm")
  private WebElement confirmBtn;
  
  [..]
  
  public void confirm() {
    confirmBtn.click();
  }
}
```

Please note that `ConfirmDialog#confirm` returns void: in fact, after confirming, the dialog closes.


## Tasks
Each of your custom tasks should extend
[BaseWebTask](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tasks/BaseWebTask.java), or
[NavigationWebTask](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tasks/NavigationWebTask.java).
The latter is for tasks that perform a navigation step, i.e. browsing to some page.

If your SUT provides a login functionality, you should define a class `ImLoggedIn`, to extend
[ImLoggedInBase](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tasks/ImLoggedInBase.java),
and define an implementation for `#loginPageClass`.


## Tests
`selenium-tinafw` fully supports and encourages to use JUnit as the testing framework.

TestNG is not recommended because it encourages bad practices like defining dependencies among tests,
and also for not being very clean, from a design point of view, in my opinion.

If you choose JUnit, you get for free a few nice features:
- HTML reports with embedded screenshots for each failing test, thanks to
  [HtmlReporter](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/rules/HtmlReporter.java)
- the ability to run each test on many different browsers (or just one)
  by simply setting the property `tinafw.browsers = chrome, firefox`
- the ability to retry a failed test for a given number of times (configurable).
  See [TestRetrier](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/rules/TestRetrier.java)
- an automatic mechanism for closing browsers as soon as a test finishes,
  as well as the option to disable such a mechanism by setting a property.
  See [BrowserManager](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/rules/BrowserManager.java)

Each test class needs to extend
[JunitWebTest](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/tests/JunitWebTest.java).

For each user involved in a test:

- set the type of the browser to open: `user.withBrowserType(browserType)`
- register his browser to BrowserManager: `browserManager.registerBrowsers`
- pass his browser to HtmlReporter: `htmlReporter.setBrowser(user.getBrowser())`

You may define all of these steps in a fixture, aka a `Before` method.

```
  @Override
  public void before() {
    user = new User().withBrowserType(browserType);
    browserManager.registerBrowsers(user.getBrowser());
    htmlReporter.setBrowser(user.getBrowser());
    user.openBrowser();
  }
```

See also [SampleWebTest](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/sample/tests/SampleWebTest.java).


## Final recommendation
We recommend developing
[outside-in](http://en.wikipedia.org/wiki/Outside%E2%80%93in_software_development).
That is, start from writing the test method, and let the IDE help you making
your way through tasks to pages.

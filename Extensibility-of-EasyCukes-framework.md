Depending on the tests you'd like to execute, you may sometimes consider EasyCukes isn't covering all the things you'd expect him to cover. For sure, you could fork the project and contribute with what's missing, but sometimes, you may just need something a little bit more specific to your context which isn't too interesting to be contributed.

Hopefully, EasyCukes is an extensible framework, and it's really easy to add whatever you want...

#Adding new steps
First thing you may need (and you probably need if you're thinking about extensions) are new steps to be used... This is actually really easy to do. You'll need Cucumber and JUnit dependencies for your project so you can write the Java using annotations... But EasyCukes is already bringing that to your project.

Then, you can simply write your own stepdefs in `src/test/java`. This is some Cucumber specific thing, so don't hesitate to have a look at Cucumber documentation for that, or take some examples in EasyCukes source code. Just keep in mind that you'll have to add those stepdefs in the glue of your tests. For this, you'll just have to complete the CucumberOptions:

```java
import org.junit.runner.RunWith;

import cucumber.api.CucumberOptions;
import cucumber.api.junit.Cucumber;

/**
 * This {@link RunCukesTest} class simply allows to specify all the options to
 * set for Cucumber in order to run it with JUnit.
 *
 * @author aneveux
 * @version 1.0
 */
@RunWith(Cucumber.class)
@CucumberOptions(features = { "classpath:features/" }, format = { "json",
		"html:target/cucumber-html-report",
"json:target/cucumber-json-report.json" }, tags = { "~@wip" }, glue = { "com.worldline.easycukes", "your.application.package" })
public class RunCukesTest {
}
```

Just specify your application package in the `glue` parameter as described in the example below.

For information, remember that Cucumber can generate for you the skeletons of methods you should use by simply executing your tests after writing the steps you need. Those won't be found in the glue (which is normal) and Cucumber will propose you the ones you need to implement.

#Overriding or using methods from the framework
As far as you have the EasyCukes dependency in your pom.xml, keep in mind you can also use, or override methods from the framework. For example, you can easily use the `DataInjector`, or the `ExecutionContext` in order to save/retrieve data to be manipulated for the tests.

You can also easily reuse all the helpers which have been developed for parsing JSon, or using SCMs.

Just have a look at our source code for examples, or ask a question in the issues if you have any specific request.
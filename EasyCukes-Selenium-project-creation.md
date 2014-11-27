Since EasyCukes relies on Maven, we'll recommend for your project using EasyCukes to use that tool too. We'll skip that part of Maven project creation in our documentation, assuming you know how to invoke an archetype, or create manually a Maven project from scratch. If that's not the case, please have a look at [Maven documentation](https://maven.apache.org/) for more information ;)

For using EasyCukes in order to test web pages, you won't need many things actually:

#POM configuration
Actually, the only thing you'll need there is to add the EasyCukes dependency:

```xml
<dependency>
	<groupId>com.worldline.easycukes</groupId>
	<artifactId>easycukes-selenium</artifactId>
	<version>1.0.0-SNAPSHOT</version>
</dependency>
```

#Browsers configuration
In order for Selenium to be able to control your browser, you'll have to install some drivers...
##Chrome
- Download and install the ChromeDriver matching with your execution platform: https://sites.google.com/a/chromium.org/chromedriver/downloads
- Update the system property `webdriver.chrome.driver` with the path of the installed driver
##Internet Explorer
- Download and install the InternetExplorerDriver matching with your execution platform: http://selenium-release.storage.googleapis.com/2.44/IEDriverServer_Win32_2.44.0.zip (for win32 for example)
- Update the system property `webdriver.ie.driver` with the path of the installed driver
##Firefox
There's nothing to do. It just works.

#JUnit Runner for basic execution
In order for your tests to be executed by Maven through JUnit, we'll just need to implement a small Runner in your project, in which you'll be able to specify some Cucumber options:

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
"json:target/cucumber-json-report.json" }, tags = { "~@wip" }, glue = { "com.worldline.easycukes" })
public class RunCukesTest {
}
```

#Parallel Execution
##Surefire plugin configuration
In order to allow parallel execution, you'll need to add some configuration in your pom.xml file for the Surefire plugin:

```xml
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
       <artifactId>maven-surefire-plugin</artifactId>
	<configuration>
		<suiteXmlFiles>
			<suiteXmlFile>target/classes/testngSuiteTests.xml</suiteXmlFile>
		</suiteXmlFiles>
		<reuseForks>false</reuseForks>
		<argLine>-Duser.language=en</argLine>
		<argLine>-Xmx512m</argLine>
		<argLine>-XX:MaxPermSize=256m</argLine>
		<argLine>-Dfile.encoding=UTF-8</argLine>
		<useFile>false</useFile>
		<testFailureIgnore>true</testFailureIgnore>
	</configuration>
</plugin>
```

##TestNGSuiteTests file
A `testngSuiteTests.xml` file should be created and located in `src/test/resources`. Here's an example of the content of this file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="run tests in parallel" parallel="tests" verbose="1"
configfailurepolicy="continue">
	<test name="Tests in FF" enabled="${firefox}">
		<parameter name="browserName" value="firefox" />
		<classes>
			<class name="your.application.package.RunCukesTestInFirefox" />
		</classes>
	</test>
	<test name="Tests in Chrome" enabled="${chrome}">
		<parameter name="browserName" value="chrome" />
		<classes>
			<class name="your.application.package.RunCukesTestInChrome"/>
		</classes>
	</test>
	<test name="Tests in IE" enabled="${ie}">
		<parameter name="browserName" value="ie" />
		<classes>
			<class name="your.application.package.RunCukesTestInIE" />
		</classes>
	</test>
</suite>
```

For sure, don't forget to modify the packages in the configuration file accordingly with your own development.

##JUnit Runners
The Runners are actually not so difficult to write, and they're just here in order to get information about the browser. You could use only one Runner, but in our case, we'll show how to define various ones in order to have all the reports separated in different folders.

###Chrome
```java
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Parameters;

import com.worldline.easycukes.commons.context.ExecutionContext;

import cucumber.api.CucumberOptions;
import cucumber.api.testng.AbstractTestNGCucumberTests;

/**
 * This {@link RunCukesTestInChrome} class simply allows to specify all the
 * options to set for Cucumber in order to run it with JUnit.
 *
 * @author aneveux
 * @version 1.0
 */
@CucumberOptions(features = "classpath:features/", format = { "json",
		"html:target/chrome/cucumber-html-report",
		"json:target/chrome/cucumber-json-report.json",
		"junit:target/chrome/cucumber-xml-report.xml" }, tags = { "~@wip" }, glue = { "com.worldline.easycukes" })
public class RunCukesTestInChrome extends AbstractTestNGCucumberTests {

	@BeforeTest
	@Parameters(value = { "browserName" })
	public void init(String browserName) throws Exception {
		ExecutionContext.put("browserName", browserName);
	}

}
```
###Firefox
```java
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Parameters;

import com.worldline.easycukes.commons.context.ExecutionContext;

import cucumber.api.CucumberOptions;
import cucumber.api.testng.AbstractTestNGCucumberTests;

/**
 * This {@link RunCukesTestInFirefox} class simply allows to specify all the
 * options to set for Cucumber in order to run it with JUnit.
 *
 * @author aneveux
 * @version 1.0
 */
@CucumberOptions(features = "classpath:features/", format = { "json",
		"html:target/firefox/cucumber-html-report",
		"json:target/firefox/cucumber-json-report.json",
		"junit:target/firefox/cucumber-xml-report.xml" }, tags = { "~@wip" }, glue = { "com.worldline.easycukes" })
public class RunCukesTestInFirefox extends AbstractTestNGCucumberTests {

	@BeforeTest
	@Parameters(value = { "browserName" })
	public void init(String browserName) throws Exception {
		ExecutionContext.put("browserName", browserName);
	}

}
```
###Internet Explorer
```java
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Parameters;

import com.worldline.easycukes.commons.context.ExecutionContext;

import cucumber.api.CucumberOptions;
import cucumber.api.testng.AbstractTestNGCucumberTests;

/**
 * This {@link RunCukesTestInIE} class simply allows to specify all the options
 * to set for Cucumber in order to run it with JUnit.
 *
 * @author aneveux
 * @version 1.0
 */
@CucumberOptions(features = "classpath:features/", format = { "json",
		"html:target/ie/cucumber-html-report",
		"json:target/ie/cucumber-json-report.json",
"junit:target/ie/cucumber-xml-report.xml" }, tags = { "~@wip" }, glue = { "com.worldline.easycukes" })
public class RunCukesTestInIE extends AbstractTestNGCucumberTests {

	@BeforeTest
	@Parameters(value = { "browserName" })
	public void init(String browserName) throws Exception {
		ExecutionContext.put("browserName", browserName);
	}

}
```

##Executing the tests in parallel
Then, in order to execute the tests in parallel, you'll just have to run Maven specifying the browsers you want to use: `mvn clean test -Dfirefox=true -Dchrome=true`
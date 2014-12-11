easycukes allows us to work with [Arquillian](http://arquillian.org/) easily (refer to https://github.com/awltech/easycukes/tree/master/easycukes-examples/easycukes-arquillian-example to see an example)   
we need only to :    
* install easycukes framework 
* install [cukesspace framwork](https://github.com/cukespace/cukespace) : framework allowing integratation between [Cucumber](https://github.com/cucumber/cucumber-jvm)and Arquillian
* configure POM file by adding dependencies 
* implement JUnit Runner to launch application    

# Install easycukes framework
refer to page [Building-EasyCukes ](https://github.com/awltech/easycukes/wiki/Building-EasyCukes) to build and 
install easyCukes framework

# Install cukesspace framework
use installation guide https://github.com/cukespace/cukespace#installation to install cukespace framework

# POM configuration
we just need to add the dependencies :	
		
### _Arquillian_
	<dependency>
		<groupId>org.jboss.arquillian</groupId>
		<artifactId>arquillian-bom</artifactId>				
		<version>1.1.5.Final</version>
	</dependency>
	<dependency>
		<groupId>org.jboss.arquillian.junit</groupId>
		<artifactId>arquillian-junit-container</artifactId>
		<scope>test</scope>
	</dependency>
### _Jboss AS container_
	<dependency>
		<groupId>org.jboss.as</groupId>
		<artifactId>jboss-as-arquillian-container-managed</artifactId>
		<version>${jboss-as.version}</version>
		<scope>test</scope>
	</dependency>
	<dependency>
		<groupId>org.jboss.spec</groupId>
		<artifactId>jboss-javaee-6.0</artifactId>
		<version>1.0.0.Final</version>
		<type>pom</type>
		<scope>provided</scope>
	</dependency>
	<dependency>
		<groupId>org.jboss.arquillian.protocol</groupId>
		<artifactId>arquillian-protocol-servlet</artifactId>
		<scope>test</scope>
	</dependency>
### _Glassfish container_
	<dependency>
		<groupId>org.jboss.arquillian.container</groupId>
		<artifactId>arquillian-glassfish-managed-3.1</artifactId>
		<version>${arquillian-glassfish.version}</version>
		<scope>test</scope>
	</dependency>
	<dependency>
		<groupId>org.apache.openejb</groupId>
		<artifactId>javaee-api</artifactId>
		<version>6.0-5</version>
		<scope>provided</scope>
	</dependency> 
               
### _Easycukes_
	<dependency>
		<groupId>com.worldline.easycukes</groupId>
		<artifactId>easycukes-selenium</artifactId>
		<version>1.0.0-SNAPSHOT</version>
	</dependency>

### _Cukespace_
	<dependency>
		<groupId>com.github.cukespace</groupId>
		<artifactId>cukespace-core</artifactId>
		<version>1.5.11-SNAPSHOT</version>
	</dependency>

# JUnit Runner

To test Arquillian in easycukes, you we'll just need to implement a small Runner in your project, in which you'll be able to specify some Arquillian and Cucumber options:

	@RunWith(CukeSpace.class)
	@Glues({ stepDefClasses.class})
	@CucumberOptions(features = { "classpath:features/" }, format = { "json",
			"html:target/cucumber-report/html", "json:target/cucumber-report.json" }, tags = { "~@wip" })
	public class RunCukesTest {
		@Deployment(testable = false)
		public static Archive<?> createDeployment() {
			return create(WebArchive.class, "myWar.war")
					.addAsWebInfResource(EmptyAsset.INSTANCE, "beans.xml")
					.addAsWebInfResource(
							new StringAsset("<faces-config version=\"2.0\"/>"),
							"faces-config.xml")
					.addAsWebResource(new File("src/main/webapp/myPage.xhtml"),
							"myPage.xhtml").addClass(MyClass.class)
					.addClass(MyController.class);
		}

	}

the annotation @RunWith means that CukeSpace framwork (https://github.com/cukespace/cukespace is a) will launch the application   
the annotation @Deployement creates and deploy the JSF application test in an embedded container server 

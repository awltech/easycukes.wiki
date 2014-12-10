allows us to work with Arquillian easily: 
In this page we will describe an example (https://github.com/awltech/easycukes/tree/master/easycukes-examples/easycukes-arquillian-example) it can be seen as two separate applications:
. The first use Arquillian used to deploy a JSF application test locally
. The second launch easycukes selenium to make GUI test this application locally deployed

# POM configuration
we just need to add the dependencies :	
		
### * . _Arquillian_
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
###  * . _Jboss AS container_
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
### * . _Glassfish container_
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
               
### * . _Easycukes_
	<dependency>
		<groupId>com.worldline.easycukes</groupId>
		<artifactId>easycukes-selenium</artifactId>
		<version>1.0.0-SNAPSHOT</version>
	</dependency>

### * . _Cukespace_
	<dependency>
		<groupId>com.github.cukespace</groupId>
		<artifactId>cukespace-core</artifactId>
		<version>1.5.11-SNAPSHOT</version>
	</dependency>
	


allows us to work with Arquillian easily: 
In this page we will describe an example (https://github.com/awltech/easycukes/tree/master/easycukes-examples/easycukes-arquillian-example) it can be seen as two separate applications:
. The first use Arquillian used to deploy a JSF application test locally
. The second launch easycukes selenium to make GUI test this application locally deployed

# POM configuration
we just need to add the Arquallian and embedded containers dependencies :
			
1. Arquillian
**	<dependency>**
		**<groupId>org.jboss.arquillian</groupId>**
		**<artifactId>arquillian-bom</artifactId>				**
		**<version>1.1.5.Final</version>**
	**</dependency>**

2. Jboss AS container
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
3. Glassfish container 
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

	


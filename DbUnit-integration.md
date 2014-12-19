[DbUnit](http://dbunit.sourceforge.net/) is an open source framwork to manage a database state throughout a test.  
In order to cover several kind of test, EasyCukes, allows to use easily and effectively the Dbunit framework.
With EasyCukes you can easily inject data in your database 2 different ways :    
* Using Cucumber : calling the avalaible step "_**fill the table \"(.*?)\ with data**_" 
* Using XML datasets : it's an DbUnit's representation of the table  
In the same way to work with Arquillian, you nedd just :    
* Configure POM file by adding dependencies,  
* Implement JUnit Runner to launch application,
  
 

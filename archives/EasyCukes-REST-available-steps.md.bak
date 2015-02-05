EasyCukes comes with a set of predefined steps you can use for testing REST services. You can use them without any additional development, and/or implement your own steps in addition to those we provide:

#Configuration files
##Setting the application configuration file
Allows to load some settings for the target application (the one you want to test).

__Syntax__: `I load the application configuration file \"(.*?)\"`

__Example__: `I load the application configuration file "/config/target"`

EasyCukes will then load the file `/config/target.properties` from the classpath of your test application.

##Setting the environment configuration file
Allows to load the environment configuration file and initialize the API configuration with the values linked to the environment on which tests are executed.

For now, the API supports the following parameters:
- proxy_host : to define the proxy port host
- proxy_port : to define the proxy port
- use_proxy : true/false
- ssl_keystore : the location of the Java keyStore file
- ssl_truststore:the location of the Java trustStore file
- ssl_password : the password to use for the keystore/trusttore

__Syntax__: `I load the environment configuration file \"(.*?)\"`

__Example__: `I load the environment configuration file "/config/env"`

EasyCukes will then load the file `/config/env.properties` from the classpath of your test application.

##Loading the default configuration files
__Syntax__: `I load the default configuration files`

EasyCukes will load the files `/env.properties` and `/target.properties` from the classpath.

#Setting the base URL
Allows to define the base url from which the REST requests will be executed. In the scenarios that makes REST calls, just specify the relative path.

__Syntax__: `the base url is \"(.*?)\"`

#Setting the date format
Setting the date format that will be used to parse the dates in the following scenarios.

__Syntax__: `I set date format \"(.*?)\"`

__Example__: `I set date format "yyyy-MM-dd"`

We'll see later in this documentation how to use the dates.

#Adding a request header
Setting a custom request header, it will be added to headers of the next REST requests.

__Syntax__: `I set the request header \"(.*?)\" to \"(.*?)\"`

__Example__: `I set the request header "Connection" to "Keep-Alive"`

#Configuration of the waiting mechanism
Setting the parameters for the waiting mechanism when calling the REST services.

__Syntax__: 
- `I set max attempts to (\\d+)`
- `I set retry interval to (\\d+) seconds`

__Example__: 
- `I set max attempts to 10`
- `I set retry interval to 5 seconds`

The API will make 10 attempts for calling a REST service and the time to wait for the next attempt is 5 seconds.

We will see below, the steps allowing to use the waiting mechanism.

#Sending a GET request
Allows to send a GET request to the path on which the request should be executed, from the base URL. It supports also absolute path.

##A simple GET request
__Syntax__: 
- `I call the \"([^\"]*)\" resource`
- `I send get to \"(.*?)\"`

__Example__: 
- `I call the "/relative_path" resource`
- `I send get to "/relative_path"`

##GET request with retry mechanism
The API will make many attempts for calling a REST service. The number of attempts and the retry interval are defined in the settings for the waiting mechanism (see above).

__Syntax__: 
- `I retry get to \"(.*?)\" until succeed`

The attempt will be repeated until response status is 200.

- `I retry get to \"(.*?)\" until response contains \"(.*?)\"`

The attempt will be repeated until response contains the expected text.

- `I retry get to \"(.*?)\" until response property \"(.*?)\" is (\"?.*\"?)`

The attempt will be repeated until response property contains the expected value.

__Example__:
- `I retry get to "/relative_path" until succeed`
- `I retry get to "/relative_path" until response contains "expected_result"`
- `I retry get to "/relative_path" until response property "job.status" is true`

The response property is the path for access to a property in the json response. In json array it is possible to filter by:
- value of an attribute like: `"items[status=OK].name"`
- index of an element in the json array like: `[0].name` or `items[0].name` if the  json array `items` is inside a json object.

#Sending a POST, PUT or DELETE request
Allows to send a POST, PUT or DELETE request to the REST service with eventual parameters in JSON format.

__Syntax__: 
- `I (post|put|delete) to \"([^\"]*)\" the parameters:`
- `I (post|put|delete) to \"(.*)\"`
- `I send post to \"(.*?)\" the parameters:`

__Example__:
- `I post to "/relative_path" the parameters:
"""
 {
  "id": 123,
  "name": "$__name__$",
  "type":"the type"      
 }
"""`

Please note that the `$__name__$` is a dynamic variable , the API will fetch the content of the variable in the context , if it is not found it will be generated and stored in the context.

#Validating the response
Validates that the response of a REST call matching the expected result.

__Syntax__: 
- `the http response code is (\"?[0-9]*\"?)`
- `the response content is:`
- `the response contains \"(.*)\"`
- `the response not contains \"(.*)\"`
- `the response property \"(.*)\" has a value`
- `the response property \"(.*)\" is (\"?.*\"?)`
- `the response property \"(.*)\" equals \"(.*)\"`
- `the response property \"(.*)\" contains \"([^\"]*)\"`
- `the response property \"(.*)\" not contains \"([^\"]*)\"`

__Example__:
- `the http response code is 200`
- `the response content is:
"""
 {
  "id": 123,
  "name": "$__name__$",
  "type":"the type"      
 }
"""`
- `the response contains "expected content"`
- `the response property "id" has a value`
- `the response property "active" is true`
- `the response property "[name=$__name__$].status" equals "ok"`
- `the response property "[0].type" contains "the type"`

#Validate the response header
Allows to Validate that the response header of a REST call matching the expected result:

__Syntax__:
- `the response header \"(.*)\" has a value`
- `the response header \"(.*)\" is \"(.*)\"`
- `the response header \"(.*)\" matches \"(.*)\"`

__Example__:
- `the response header "Set-Cookie" has a value`
- `the response header "Set-Cookie.JSESSIONID" has a value`

The API allows to get a header value from response by his name, it is also possible to get an attribute from a header value. In the example we get the attribute "JSESSIONID" from the header having the name equals "Set-Cookie".

#Validate the content of parameters
Validates that the parameter matches the expected result.

__Syntax__:
- `the parameter \"(.*?)\" contains \"(.*?)\"`
- `the parameter \"(.*?)\" equals \"(.*?)\"`

__Example__:
- `the parameter "jobname" contains "expected content"`
- `the parameter "jobname" equals "expected content"`

#Setting values for parameters
Allows to set a value for a specific parameter which​​ will be used as a variable in the following scenarios. The value is stored in the context and it will replace the variable associated to that parameter (`$__parameter__$`).

__Syntax__:
- `I set the parameter \"(.*?)\" to response content`
- `I set the parameter \"(.*?)\" to response property \"(.*?)\"`
- `I set the parameter \"(.*?)\" to response header \"(.*?)\"`
- `I set the parameter \"(.*?)\" to html input value \"(.*?)\"`
- `I set randomly the parameter \"(.*?)\" to an item in response array`
- `I set randomly the parameter \"(.*?)\" to property \"(.*?)\" in response array`
- `I set the parameter \"(.*?)\" to \"(.*?)\"`
- `I set the date parameter \"(.*?)\" to \"(.*?)\"`

__Example__:
- `I set the date parameter "dateref" to "2014-12-01"`

Using the format already defined previously in the step: `I set the date format "yyyy-MM-dd"`.

#Expressions and keywords
For now, the API supports only the expressions and keywords of type date.

##Keywords
Keywords that can be used are _today_, _yesterday_ and _tomorrow_. The step that allows to use keywords is:

__Syntax__:
- `I set the parameter \"(.*)\" to (today|yesterday|tomorrow)`

__Example__:
- `I set the parameter "mydate" to today`
- `I set the parameter "mydate" to yesterday`
- `I set the parameter "mydate" to tomorrow`

##Expressions
An expression can be an addition of a number of days, months or years to a date of reference or just a string in a date format.

The date of reference is defined by one of the keywords today, yesterday or tomorrow. It is possible to add a negative number.

Expressions are defined using braces.

Below are some examples of using the steps that support expressions:
- `the response property "mydate" is "{today+30 day}"`
- `the response property "mydate" contains "{yesterday-3 month}"`
- `I set the parameter "mydate" to "{tomorrow-3 year}"`
- `I retry get to "/relative_path" until response property "mydate" is "{2014-12-01}"`
- `I retry get to "/relative_path" until response contains "{today+5}"`

By default, the number of days that will be used in the addition.
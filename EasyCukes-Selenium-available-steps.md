#Navigation Steps

###Interact with browser

- `navigate to path "(.*?)"`
- `refresh the page`
- `close the browser`

###Switch to window/Page

- `switch to new window`
- `switch to previous window`
- `switch to frame having id "(.*?)"`
- `switch to frame having name "(.*?)"`
- `switch to frame having class "(.*?)"`
- `switch to frame having css "(.*?)"`
- `switch to frame having link "(.*?)"`
- `switch to frame having tag "(.*?)"`
- `switch to frame having xpath "(.*?)"`
- `switch to main content in page`

#Alert Steps

- `send a text "(.*?)" to alert`
- `accept the alert`

#Click Elements

- `click element having id "(.*?)"`
- `click element having name "(.*?)"`
- `click element having class "(.*?)"`
- `click element having css "(.*?)"`
- `click element having link "(.*?)"`
- `click element having tag "(.*?)"`
- `click element having xpath "(.*?)"`

If one of previous does not work:

- `move to and click element having id "(.*?)"`
- `move to and click element having name "(.*?)"`
- `move to and click element having class "(.*?)"`
- `move to and click element having css "(.*?)"`
- `move to and click element having link "(.*?)"`
- `move to and click element having tag "(.*?)"`
- `move to and click element having xpath "(.*?)"`

#Submit button

- `submit element having id "(.*?)"`
- `submit element having name "(.*?)"`
- `submit element having class "(.*?)"`
- `submit element having css "(.*?)"`
- `submit element having link "(.*?)"`
- `submit element having tag "(.*?)"`
- `submit element having xpath "(.*?)"`

#Input Steps

###To enter text into input field

- `send a text "(.*?)" to element having id "(.*?)"`
- `send a text "(.*?)" to element having name "(.*?)"`
- `send a text "(.*?)" to element having class "(.*?)"`
- `send a text "(.*?)" to element having css "(.*?)"`
- `send a text "(.*?)" to element having link "(.*?)"`
- `send a text "(.*?)" to element having tag "(.*?)"`
- `send a text "(.*?)" to element having xpath "(.*?)"`

###To select option value in Dropdown List

- `select element having id "(.*?)" by value "(.*?)"`
- `select element having name "(.*?)" by value "(.*?)"`
- `select element having class "(.*?)" by value "(.*?)"`
- `select element having css "(.*?)" by value "(.*?)"`
- `select element having link "(.*?)" by value "(.*?)"`
- `select element having tag "(.*?)" by value "(.*?)"`
- `select element having xpath "(.*?)" by value "(.*?)"`
- `select element having id "(.*?)" by value "(.*?)"`

###To select option text in Dropdown List

- `select element having name "(.*?)" by text "(.*?)"`
- `select element having class "(.*?)" by text "(.*?)"`
- `select element having css "(.*?)" by text "(.*?)"`
- `select element having link "(.*?)" by text "(.*?)"`
- `select element having tag "(.*?)" by text "(.*?)"`
- `select element having xpath "(.*?)" by text "(.*?)"`

#Assertion Steps

###To assert element text

- `the element having id "(.*?)" should contain "(.*?)"`
- `the element having name "(.*?)" should contain "(.*?)"`
- `the element having class "(.*?)" should contain "(.*?)"`
- `the element having css "(.*?)" should contain "(.*?)"`
- `the element having link "(.*?)" should contain "(.*?)"`
- `the element having tag "(.*?)" should contain "(.*?)"`
- `the element having xpath "(.*?)" should contain "(.*?)"`
- `the text of the page source should contain "(.*?)"`

###To assert element attribute

- `the attribute "(.*?)" of element having id "(.*?)" should contain "(.*?)"`
- `the attribute "(.*?)" of element having name "(.*?)" should contain "(.*?)"`
- `the attribute "(.*?)" of element having class "(.*?)" should contain "(.*?)"`
- `the attribute "(.*?)" of element having css "(.*?)" should contain "(.*?)"`
- `the attribute "(.*?)" of element having link "(.*?)" should contain "(.*?)"`
- `the attribute "(.*?)" of element having tag "(.*?)" should contain "(.*?)"`
- `the attribute "(.*?)" of element having xpath "(.*?)" should contain "(.*?)"`

###To assert element visibility

- `the element having id "(.*?)" should be present`
- `the element having name "(.*?)" should be present`
- `the element having class "(.*?)" should be present`
- `the element having css "(.*?)" should be present`
- `the element having link "(.*?)" should be present`
- `the element having tag "(.*?)" should be present`
- `the element having xpath "(.*?)" should be present`
- `the element having id "(.*?)" should not be present`
- `the element having name "(.*?)" should not be present`
- `the element having class "(.*?)" should not be present`
- `the element having css "(.*?)" should not be present`
- `the element having link "(.*?)" should not be present`
- `the element having tag "(.*?)" should not be present`
- `the element having xpath "(.*?)" should not be present`

###To assert Notification messages

- `the notification message should be "(.*?)"`

#Progress Steps

###To define the elements representing the containers of the notification and the loading progress
- `the loading progress is identified by the element having (id|name|class|css|link|tag|xpath) "(.*?)"`
- `the notification is identified by the element having (id|name|class|css|link|tag|xpath) "(.*?)"`

###To enable the wait for the notification message to become invisible before starting each operation
- `enable the waiting for notification to be hidden`

###To wait for specific element to display

- `wait until element having id "(.*?)" is present`
- `wait until element having name "(.*?)" is present`
- `wait until element having class "(.*?)" is present`
- `wait until element having css "(.*?)" is present`
- `wait until element having link "(.*?)" is present`
- `wait until element having tag "(.*?)" is present`
- `wait until element having xpath "(.*?)" is present`

###To wait for specific element contains a text

- `wait until element having id "(.*?)" contains "(.*?)"`
- `wait until element having name "(.*?)" contains "(.*?)"`
- `wait until element having class "(.*?)" contains "(.*?)"`
- `wait until element having css "(.*?)" contains "(.*?)"`
- `wait until element having link "(.*?)" contains "(.*?)"`
- `wait until element having tag "(.*?)" contains "(.*?)"`
- `wait until element having xpath "(.*?)" contains "(.*?)"`

###To wait for loading specific attribute of an element

- `wait until loading the attribute "(.*?)" of element having id "(.*?)"`
- `wait until loading the attribute "(.*?)" of element having name "(.*?)"`
- `wait until loading the attribute "(.*?)" of element having class "(.*?)"`
- `wait until loading the attribute "(.*?)" of element having css "(.*?)"`
- `wait until loading the attribute "(.*?)" of element having link "(.*?)"`
- `wait until loading the attribute "(.*?)" of element having tag "(.*?)"`
- `wait until loading the attribute "(.*?)" of element having xpath "(.*?)"`

###To wait with specific timeout

- `wait (\\d+) seconds for element having id "(.*?)" contains "*"`
- `wait (\\d+) seconds for element having name "(.*?)" contains "*"`
- `wait (\\d+) seconds for element having class "(.*?)" contains "*"`
- `wait (\\d+) seconds for element having css "(.*?)" contains "*"`
- `wait (\\d+) seconds for element having link "(.*?)" contains "*"`
- `wait (\\d+) seconds for element having tag "(.*?)" contains "*"`
- `wait (\\d+) seconds for element having xpath "(.*?)" contains "*"`

###To wait for specific time

- `wait for (\\d+) seconds`
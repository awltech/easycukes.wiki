Two different configuration files exist for EasyCukes. Those are using the [YAML](http://yaml.org/) format.

#Environment

The first one, `environment.yml` allows to describe everything which is related to the environment on which the tests we'll be executed. It allows to define your proxy, for example, or some values to be used by Selenium for its configuration. Here's an example of this file:

```yml
proxy:
  host: proxy
  port: 3128
  enabled: false
selenium:
  target_browser: firefox
  use_remote: false
  selenium_remote_address: http://127.0.0.1:4444/wd/hub
  chrome_driver_path: null
  ie_driver_path: null
  default_timeout: 10
```

Please note that things here are optional, so if you're not using selenium, for example, you can simply bypass this part.

Please consider also that you can define variables to be used in the tests in this file using this syntax:

```yml
variables:
  key: value
```

Using this, it'll be possible for you to retrieve this variable from the feature files directly using the common syntax: `$__key__$`.

#Target

The second file you may use for EasyCukes is `target.yml` which allows to describe the configuration linked to the environment about which the tests are related. For example, if you're testing your production server, this file should refer to it.

Here's an example of the content of this file:

```yml
credentials:
  username: toto
  password: my-strong-password
variables:
  baseurl: https://github.com
  email: toto@mail.com
```

Here you can define some credentials to be used if there's authentication in your application. Also, it's possible for you as in the first file to define some variables to be used directly from the feature files, as illustrated in this example.

#Developers

Also, keep in mind that if you're extending EasyCukes, it's possible for you to extend the way the configuration is managed by extending the `Configuration` object from EasyCukes. It'll allow you for example to define new parts of the configuration file such as:

```yml
something_else:
  other_variables: values
```

Just have a look at the source code, it's really easy ;)
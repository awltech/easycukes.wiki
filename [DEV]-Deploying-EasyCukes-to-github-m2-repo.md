Thanks to this guy on StackOverflow: 
- http://stackoverflow.com/questions/14013644/hosting-a-maven-repository-on-github

It's now possible (and easy) to deploy EasyCukes binaries on a github hosted m2 repo.

The only thing you need to follow right now is:

#Github credentials
Store your github credentials in your local settings.xml file:
```xml
<!-- NOTE: MAKE SURE THAT settings.xml IS NOT WORLD READABLE! -->
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR-USERNAME</username>
      <password>YOUR-PASSWORD</password>
    </server>
  </servers>
</settings>
```

For sure, we strongly recommend you to encrypt the password you're typing. Please refer to that documentation: https://maven.apache.org/guides/mini/guide-encryption.html explaining how to do it easily.

#Actually deploy...
Then, the only thing you have to do is running a `mvn clean deploy` command as soon as you want your artifacts to be deployed on our m2 repository ;)
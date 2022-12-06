# Visual Studio Code

Visual Studio Code is an IDE developed by Microsoft. It is cross-platform, which is why it is very popular, as well as having good integration with Git. This IDE is open source so it has a large number of extensions. Visual Studio Code is a streamlined code editor that provides many facilities for writing, debugging, and testing code.


1. You can download and install Visual Studio Code which includes the necessary extensions to work with Java. You can follow the installation with the following official tutorial by Microsoft: [Java in Visual Studio Code](https://code.visualstudio.com/docs/languages/java)

<img width="1728" alt="VScode_Java" src="https://user-images.githubusercontent.com/92328398/205846205-eaa63cf5-cffd-4b80-aacf-07c68b503deb.png">

&nbsp;

2. You must install the following extensions for Spring to work in VS Code. 
* [Spring Boot Dashboard](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-spring-boot-dashboard)
* [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)
* [Spring Boot Tools](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-spring-boot)
* [Spring Initializr Java Support](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-spring-initializr)

<img width="1728" alt="VSCode_Spring" src="https://user-images.githubusercontent.com/92328398/205849907-8cac8777-ed46-4768-b91d-96203f62f207.png">

&nbsp;

3. Now that we have our IDE ready to run our Spring solution, we can run our Java Spring solution to do it, you can do it from the Spring Boot Dashboard in the Apps section.

   The first time we run the project it creates the file called launch.json you can find it inside the .vscode folder

<img width="1724" alt="VScode_runSpring" src="https://user-images.githubusercontent.com/92328398/205853819-aa22eb72-edfa-4c79-9d51-04611443de2e.png">

&nbsp;

4. You can configure the arguments at runtime by modifying the launch.json file in the "args" section and paste the next command

```text 
--spring.config.additional-location=/Users/YourUserName/secret/application.properties 
```



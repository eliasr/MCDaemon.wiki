Welcome to the My Custom Daemon (MCDaemon) wiki!

Before using MCDaemon, consider reading the section about security.

**Glossary:**

User / Client = a person who interacts with the daemon though a web browser.

Host = The machine running the Daemon and providing services for the users.

Administrator = Administrator and/or owner of the Host.

Services = Applications that are connected to the internet and can be used by users, (ex: game servers)

# What is MCDaemon?

My Custom Daemon (MCDaemon) is an application that runs in the background and allow users to switch between and interact with active services though a web browser.

This allows a host to provide multiple services and lets the users select **one** of them to be active for usage. Examples of services are: Gaming servers, file sharing services, printing service, and other executables that the host's administrator wants to provide but are limited by resources, time or concerned for long term security.

The name and initiative for this project originates from Minecraft and my friends need to switch between multiple MC servers that had different mod packs. To do so it was necessary to manually shut down and start the right server, and due to the host's limited RAM and CPU, restarts could also be needed after hours or days of persistent running a server.

The project was a challenge to myself, motivated by the demand for this solution by my friends. As PHP had several issues with the exec() command (limited access and other mishaps), I decided to do my own backend solution that aimed to resolve the specific issue of switching between Minecraft servers.
It didn't take long to realize that the solution also can be used with different services, and due to the level of customization more or less only being limited by what a bat script can do, the name became My Custom Daemon.

## What is the problem MCDaemon tries to resolved?

MCDaemon primary target is to provide multiple services for users when they need them, but release the administrator from the burden of manually switching between services, which can be necessary for smaller eco-friendly computers as they lack the resources to run multiple services at once. The administrator might also be interested in sharing services for only a limited time, due to safety concerns or interest in reducing power usage on empty game servers.

More than anything its main feature is to provide a limited control of the services on the host without the assistance of the administrator. In the current version this is based on trust between the user and the administrator as no login system has been implemented.

## What are the limitations of MCDaemon

* MCDaemon only allow for *one* server to run at any time (for now). (you can however run multiple MCDaemon instances; consider separating heavy services from light ones to ensure that the host can endure running multiple services).
* MCDaemon is currently only in English.
* MCDaemon doesn't have a login module and therefore leaves everything open to any client. Currently security is based on trust. There is neither a logging system.
* MCDaemon is not ideal for every kind of service, as it only can start, stop and send an input string of 200 characters, a printer/fax service would not be well supported. (you can chance the limit in the source code)
* MCDaemon needs to be closed and opened to apply the changes to the configuration. The configuration form needs to provide more features.
* MCDaemon web page must be refreshed to get updates.
* MCDaemon is currently only for Windows.

Some of these issues will be improved in a near future. The bigger ones that require development of new modules would need an interest from you guys. So feel free to comment and add issues to the project as that would be a motivator for me to improve the project.

### Safty

Improper use of MCDaemon could lead to vulnerabilities or damage:

MCDaemon utilizes the command console to start the services. It has an exit command appended, so unless something in a bat script is preventing the program to end, it should end and cannot be abused.
But if you ask it to run an insecure program, command console itself or a bat with "rm *" it will do so and the host could be exposed to damage or malicious activity.

A few barriers have been set up to reduce potential abuse.
* In the config the input command line can be enabled or disabled for individual servers.
* Only 200 characters will be taken as input.
* The Daemon only returns the webpage, output file or error message to the GET request. It doesn't even read these responses from files.

Keep the following in mind when using MCDaemon:
* The system is open to anyone unless the port are restricted to only accept certain IP's on the router.
* The system is naive, when someone starts an inactive server or stops the current service, it will do so.
* There is currently no log system and thereby no way to trace potential abusers.
* Consider the cons and pros of the input command line before using it. It can be abused to tangle with your services.
* Without the login module this system requires trust and was developed with that in mind, be sure to have an agreement with the people you allow to use the system to avoid incidents.

### Comments:

Over the next week this wiki will be updated with relevant information. I also intend to develop a login module within long to improve the security and allow for the possibility of restricted usage and hidden services.
Feel free to see my other projects at www.ringhauge.dk 






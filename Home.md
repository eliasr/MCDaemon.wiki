Welcome to the MCDaemon wiki!

Before using MCDaemon, consider reading the section about security.

Glossary:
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
* MCDaemon is currently only in english.
* MCDaemon is 







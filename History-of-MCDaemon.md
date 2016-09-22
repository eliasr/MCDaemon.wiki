#History
MCDaemon is strictly speaking not a daemon, but an application. It was made to provide users with the ability to switch between hosted game servers, without the need of my attention.  
I thought I could use PHP as a solution but it provided problems in terms of system rights and control, leaving processes running in the background without any kind of interaction and lacking the ability to properly terminate them.

I decided I wanted to resolve the issue by making a background process that used a socket TCP connection to process commands and call or terminate the game servers as needed. As I proceeded with the work the focus on Minecraft servers became more generalized and the daemon part could use a menu for configuration.  
Likewise the need for a windows client to send commands to MCDaemon seemed like a complexity when the interface for selecting the services should be so simple, so I chose to provide a web solution.

It was no longer a deamon for switching minecraft servers, but the idea of the application is mainly to be used as a background process that initiate and stops services, hence the daemon was kept in the name. MC stand for My Custom as it generally can run anything command prompt can, and as a tribute to the origin for making the application, switching between multiple minecraft servers.

Having more than just a functional prototype, I decided that it would be worthwhile to polish it, put it on my CV and share it with you.



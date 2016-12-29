# Installing BungeeSpider-Suite 
- - - -
## Prerequisites 
+ To install you first need a BungeeCord Proxy server running the proper version. 
+ You will also need Spigot/Craftbukkit servers. They do not have to be connected to the BungeeCord Proxy but they do need an active Internet connection.
+ The last thing you need is the downloaded BungeeSpider-Suite files.

### Knowledge Prerequisites 
+ How to open ports or know your open ports
+ Understand how to obtain your ip for each server.
+ Proper YAML configuration

### BungeeSpider-Server files
+ BungeeCord Plugin
+ [Java Mail](https://java.net/projects/javamail/pages/Home) and [Activation](http://www.oracle.com/technetwork/articles/java/index-135046.html) Libs

### BungeeSpider-Client files
+ Spigot/Bukkit Plugin

- - - -
## Installing BungeeSpider-Server
1. Place '*BungeeSpider-Server.jar*' into your plugins folder on your BungeeCord Proxy.
1. Create a new folder in the plugins folder of the BungeeCord Proxy called '*lib*'.
1. Place(rename if needed) '*mail.jar*' and '*activation.jar*' inside your new '*lib*' folder.
1. Start your BungeeCord Proxy.
  
Plugins Folder:  
![Plugins folder Structure](http://i.imgur.com/yJFmnIY.png)  
lib Folder:  
![lib folder Structure](http://i.imgur.com/wgFauZ2.png)  

You should see some messages with the '*[BSS]*' prefix and one should say 'Starting Server Connection server.'. If not please try changing the port number to a open and unused port then retry. If that does not work please retry the above steps.  
![BungeeCord Proxy Console](http://i.imgur.com/TyxmIPU.png)  
 Your BungeeCord Proxy now has BungeeSpider-Server enabled, you now need to setup each of your 'client' or Spigot/Craftbukkit servers with BungeeSpider-Client. 

\* A good idea is to go into the 'ip_table.yml' config and switch '*unrecognized-ip-allow*' to true and in the 'serverprops.yml' switch '*debug*' to true also. You can switch them back once you are done installing. It helps obtain the ip address you will need to add. You will need to stop the proxy to edit the files. 
- - - -
## Installing BungeeSpider-Client
2. Place '*BungeeSpider-Client.jar*' into your plugins folder on your Spigot/CraftBukkit server.
2. Start then stop your Spigot/Craftbukkit.
2. Configure your BungeeSpider-Server settings in the 'config.yml' on the Spigot/Craftbukkit server.
2. Start your Spigot/Craftbukkit server.
  
Plugins Folder:  
![Plugins Folder Structure](http://i.imgur.com/E5F1FNd.png)  
\* Take note of your servers ip address  
Now you can jump over to your BungeeCord Proxy console.

3. Add your Spigot/Craftbukkit server's ip address to the allowed ip addresses using the '*bss addip [ip]*'

This allows your servers ip address to access the BungeeSpider-Server. You can also block ip's in the 'ip_tableyml' config.  
  
Now you repeat the Above steps for each Spigot/Bukkit server you have. These servers do not have to be on the same BungeeCord Network as BungeeSpider-Server creates a separate server for the clients to connect to.  
  
Also if all your servers are hosted on the same computer you can skip everything to do with opening ports as they do not need to be open.  
  
If two or more of your servers use the same ip then you only need to add it to the list once.
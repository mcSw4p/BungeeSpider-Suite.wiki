# Creating a project
In this tutorial we will be using the [Eclipse IDE](https://eclipse.org/) because that's the one I know. 

Keep in mind that you will want to build against the version you are intending to make an addon for. So let's say you want to make an Addon for BSS BungeeCord, you need to choose the jar file for the BungeeCord version of BSS to add to your build path.

**This is subject to be out of date, I will keep it as updated as I can until I get a full release pushed out.**  
**Status: Updated**

### Prerequisites
* Java [JDK and JRE](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
* [Eclipse IDE](https://eclipse.org/)
* [BungeeSpider Suite](https://sites.google.com/view/bungeespider/downloads?authuser=0) files
* A good understanding of how Java works


The first thing you will want to do is create your Project in eclipse. So goto **New > Project > Maven Project** and create a new Maven Project. Then you can either add your **Maven dependencies** or add the **jar file** of the version of BungeeSpider you are making an addon for to your build path. 

## BungeeSpider-Server Addon

\* Maven Repositories will soon be available

Next step is to create your Main Class. Here is an example class to get you started. Addons are based off of Spigot's Plugins so they are inherently the same layout. The main focus is on the [BungeeSpider API](). 

```java
package net.wynsolutions.ex;

import net.wynsolutions.bss.addons.Addon;

public class ExampleAddon extends Addon{

	@Override public void onEnable() {
        super.onEnable();
    }
	
	@Override public void onDisable() {
        super.onDisable();
    }

	@Override public void onLoad() {
        super.onLoad();
    }

}
```

## BungeeSpider-Client Addon

\* Maven Repositories will soon be available

Next step is to create your Main Class. Here is an example class to get you started. Addons are based off of Spigot's Plugins so they are inherently the same layout. The main focus is on the [BungeeSpider API](). 

```java
package net.wynsolutions.ex;

import net.wynsolutions.bsc.addons.Addon;

public class ExampleAddon extends Addon{

	@Override public void onEnable() {
        super.onEnable();
    }
	
	@Override public void onDisable() {
        super.onDisable();
    }

	@Override public void onLoad() {
        super.onLoad();
    }

}
```

## Creating your Spider.yml
All Addons must have a **spider.yml** file in its root directory. Just like a plugin.yml or bungee.yml. Simply right click your project **New > File** and name it *spider.yml*. 

![Spider.yml file location](http://i.imgur.com/Cbk8vad.png)

Inside that file should look like the following, with your values of course. The Addon name shouldn't contain spaces and the version can be anything but should be incremental like *0.0.1* or *0.0.1-SNAPSHOT*. 

\* Note that the only difference in the Server and Client *spider.yml* file is the last variable. This is meant to help not place a addon in the wrong folder, a BungeeSpider Server will not load client addons and vice versa. 

\* Also note that commands do not have to be defined in this file like Spigot/Bukkit. 

### Server Spider.yml
```text
name: Addon_name
main: path.to.main.class
version: 0.0.1
author: yourName
server: yes
```
### Client Spider.yml
```text
name: Addon_name
main: path.to.main.class
version: 0.0.1
author: yourName
client: yes
```
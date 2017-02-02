#Client in Windows
-------
###Requirements
* Java Runtime Environment 1.7+ [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Web browser (Firefox comes with socks5 support, Chromer we recommend you installing [SwitchyOmega](https://switchyomega.com/))

###① Download

Get the [latest version](/ZhangJiupeng/AgentX/releases)

###② Prepare for your browser
#### **Chrome (Download and install SwitchyOmega first)**
1. Click the SwitchyOmega button and then click on `option` to enter the configuration page
2. Click `import/export`
3. Type `https://zhangjiupeng.com/agentx/OmegaOptions.bak` in the `recovery` text area
4. Click `recovery` to finish configuration and select `auto switch` to start the service, [Details](https://switchyomega.com/settings.html)


#### **Firefox**
1. Click Options - Advanced - Network, or type `about:preferences#advanced` directly in the address bar
2. Click Settings and see <http://proxysection.blogspot.com/2015/02/how-to-use-socks-5-proxy-with-firefox.html>

###③ Configure and Run
[![GIF](http://7xp1jv.com1.z0.glb.clouddn.com/agentx-client-setup.gif)](http://7xp1jv.com1.z0.glb.clouddn.com/agentx-client-setup.gif)

1. Unzip the file, modify the config.json in your root path, such as shadowsocks, you can directly modify the `serverHost` to your server's ip, `serverPort` for your server's port, and specify the `encryption` and `password`, for other configuration options, see [Quick Configuration Templates] (https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Client#quick-configuration-templates)
2. 
   * Start Once: Double-click the `console.bat` in the root directory, then the browser pops up the AgentX console, indicating that the program starts successfully! (If the user cannot access the Internet, check your configuration again if is consistent with the server-side program)
   * Start in Windows Service: execute `install.bat` to install first, then execute the `agentx.exe` and click the `start` button to start, `stop` button to stop, execute `remove.bat` to fully uninstall.
   * View traffic statistics, use your browser and visit <http://console.agentx.cc> to access.
3. Any questions, by creating [issue](https://github.com/ZhangJiupeng/AgentX/issues/new) or emailing to <zhang_jiupeng@126.com> for further contacts, your star is my motivation to continue to update this repo!
#Client in Windows
-------
###Requirements
* JDK-1.8 [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Browser with Socks5 support(Firefox comes with socks5 support, Chromer we recommend installing [SwitchyOmega](https://switchyomega.com/))

###① Download

Get the [latest version](/ZhangJiupeng/AgentX/releases)

###② Prepare for your browser
#### **Chrome (Download and install SwitchyOmega first)**
![](https://camo.githubusercontent.com/6b1722119d9d8a3cdea4b48aac7ef7c5eaae762c/68747470733a2f2f7a68616e676a697570656e672e636f6d2f74656d702f6167656e74782f312e6a7067)

1. Click 'Options' to enter the configuration page
2. Create a new profile -> Proxy
3. Set the mode as Socks5, proxy server 127.0.0.1, port 1080
4. If AutoProxy, is needed, go ahead for the new automatic switching mode, [Details](https://switchyomega.com/settings.html)


#### **Firefox**
1. Click Options - Advanced - Network, or type `about:preferences#advanced` directly in the address bar
2. Click Settings and see <http://proxysection.blogspot.com/2015/02/how-to-use-socks-5-proxy-with-firefox.html>

###③ Configure and Run
```json
  {
    "localHost": "0.0.0.0",
    "localPort": 1080,
    "mode": "agentx",
    "serverHost": "0.0.0.0",
    "serverPort": [9999],
    "protocol": "shadowsocks",
    "encryption": "aes-256-cfb",
    "password": "my_password",
    "process": ["encrypt"]
  }
```
1. Unzip the file, modify the config.json in your root path, such as shadowsocks, you can directly modify the `serverHost` to your server's ip、`serverPort` for your server's port，and specify the `encryption` and `password`, for other configuration options, see [Quick Configuration Templates] (https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Client#quick-configuration-templates)
2. 
   * Start Once: Double-click the `console.bat` in the root directory, then the browser pops up the AgentX console, indicating that the program starts successfully! (If the user cannot access the Internet, check your configuration again if is consistent with the server-side program)
   * Start in Windows Service: execute `install.bat` to install first, then execute the `agentx.exe` and click the `start` button to start, `stop` button to stop, execute `remove.bat` to fully uninstall.
   * View traffic statistics, use your browser and visit `http://console.agentx.cc` to access.
3. Any questions, by creating [issue](https://github.com/ZhangJiupeng/AgentX/issues/new) or emailing to <zhang_jiupeng@126.com> for further contacts, your star is my motivation to continue to update this repo!
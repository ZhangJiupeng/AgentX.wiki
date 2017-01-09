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
3. Set the agency agreement as Socks5, proxy server 127.0.0.1, port 1080, see [pic](https://camo.githubusercontent.com/503e1b14a8957d05d5c30032bdb81f10d5df385b/68747470733a2f2f7a68616e676a697570656e672e636f6d2f74656d702f6167656e74782f382e6a7067)
4. If AutoProxy, is needed, go ahead for the new automatic switching mode, see [pic](https://camo.githubusercontent.com/e4e970eb5c88c47822f37f440c14a92ac2eca208/68747470733a2f2f7a68616e676a697570656e672e636f6d2f74656d702f6167656e74782f352e6a7067)


#### **Firefox**
1. Click Options - Advanced - Network, or type `about:preferences#advanced` directly in the address bar
2. Click Settings and see

![](https://camo.githubusercontent.com/63560b93c82c1054d3b711d540cb4c268e989d17/68747470733a2f2f7a68616e676a697570656e672e636f6d2f74656d702f6167656e74782f392e6a7067)

###③ Configure and run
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
2. Double-click the .exe file in the root directory (if the current version does not have the .exe file, please run the .bat file), then the browser pops up the AgentX console, indicating that the program starts successfully! (If the user cannot access the Internet, check your configuration again if is consistent with the server-side program)
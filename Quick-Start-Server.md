# Server in Linux
-------
### Requirements
Java Runtime Environment 1.7+ [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

Ubuntu/Debian:
```
apt-get install oracle-java8-installer
```
CentOS:
```
yum install jdk-8u25-linux-x64.rpm
```
### ① Download

Get the [latest version](/ZhangJiupeng/AgentX/releases) from you browser.

Or by command line:
```
wget https://github.com/ZhangJiupeng/AgentX/releases/download/v1.2/agentx-server-1.2-beta.tar.gz
```
or
```
wget https://zhangjiupeng.com/agentx/agentx-server-1.2-beta.tar.gz
```

### ② Configure and Run
![](http://7xp1jv.com1.z0.glb.clouddn.com/agentx-server-setup.gif)
```json
  {
    "host": "0.0.0.0",
    "port": 9999,
    "relayPort": [],
    "protocol": "shadowsocks",
    "encryption": "aes-256-cfb",
    "password": "my_password",
    "process": ["encrypt"],
    "dnsCacheCapacity": 1000,
    "writeLimit": 0,
    "readLimit": 0
}
```
1. Unzip the file, modify the config.json in your root path, such as shadowsocks, you can directly specify the `encryption` and `password`, for other configuration options, see [Quick Configuration Templates] (https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Server#quick-configuration-templates)
2. 
   * Start Once: Execute `/path/to/bin/agentx console` in Command Line, `Ctrl+C` to exit;
   * Start in the background: Execute `/path/to/bin/agentx start` in Command Line, `/path/to/bin/agentx stop` to exit;
   * Start with linux: Execute `/path/to/bin/agentx installstart` to setup and run, `/path/to/bin/agentx remove` to uninsall
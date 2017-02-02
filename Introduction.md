**"Do not easily trust any part of the communication, to ensure the absolute security, please let everything in your control."**

## What is AgentX
**AgentX** is a [Socks5](https://www.ietf.org/rfc/rfc1928.txt) proxy based on [Netty](http://netty.io/), which can be used to pass the [GFW](https://en.wikipedia.org/wiki/Great_Firewall), support encryption, obfuscation, compression and masquerading in data transmission (allowing flexible configuration of multiple data processes), compatible with [Shadowsocks](https://shadowsocks.org/). It supports traffic monitoring and reserved custom protocol development interface (Note: This project is not the implementation of RFC2741)

## Why AgentX
To make it easy, you can go directly to the [Quick Start](https://github.com/ZhangJiupeng/AgentX/wiki/Introduction#how-to-use-agentx). Before I started AgentX, I've seen a lot of unreliable implementations of Shadowsocks, some of which implement "table" only, or a "fixed [IV](https://en.wikipedia.org/wiki/Initialization_vector )", etc. We need to pay attention that the socks-proxy software, when taking the web page back to the client, the data relies on the proxy itself to keep confidential, and should not be required to the upper protocol (such as https) to encrypt the communication, after all, there are too many unsafe protocols that based on the TCP.

In addition, with the popularity of passing the firewall, GFW has become more powerful, and unfortunately, in addition to the early detect of the traditional agreements (like HTTP and SSL), GFW is likely to have enabled the machine learning based [DPI](https://en.wikipedia.org/wiki/Deep_packet_inspection) (Deep Packet Detection) system, which will have more accurate identification of the export traffic and block their accessing. Therefore, the agreement itself has become an awful feature. Fortunately, AgentX has reserved the protocol development interface and the data processing process interface (document will offer in future). For avoiding traffic characteristics, AgentX provides a random byte-padding wrapper that can wrap small-size-data (but waste some network bandwidth) and provides random port access.

As we all know, encryption is the elimination of the characteristics of the data itself, it is the process to make the ordered data "disorder". In contrast, masquerade provides a strong feature that exposes the wrong characteristics of the target data to achieve the desired effect. Therefore, in addition to the AgentX provides a more stable encryption scheme, but also supports the HTTP masquerade, to activate the GFW HTTP-detect-mode.

Finally, AgentX's purpose of existence is not to provide a Shadowsocks reproduction, but rather want to provide you with a complete Socks GFW-evading solution.

## How to use AgentX

* Client

  * [Quick Start](https://github.com/ZhangJiupeng/AgentX/wiki/Quick-Start-Client) 
  * [Configuration](https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Client) 


* Server

  * [Quick Start](https://github.com/ZhangJiupeng/AgentX/wiki/Quick-Start-Server) 
  * [Configuration](https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Server)
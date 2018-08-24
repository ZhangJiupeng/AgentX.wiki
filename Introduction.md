## What is AgentX
**AgentX** is a [Socks5](https://www.ietf.org/rfc/rfc1928.txt) proxy based on [Netty](http://netty.io/), which can be used to bypass the [GFW](https://en.wikipedia.org/wiki/Great_Firewall). It supports data encryption, obfuscation, compression and masquerading during transmission (and allows customize of multiple data processes). AgentX also compatible with [Shadowsocks](https://shadowsocks.org/). Besides, it supports traffic monitoring and have custom protocol development interface reserved (Please notice that the project is not the implementation of RFC2741)

## Why AgentX
To make it easy, you can go directly to the [Quick Start](https://github.com/ZhangJiupeng/AgentX/wiki/Introduction#how-to-use-agentx). Before I started AgentX, I've seen a lot of unreliable implementations of Shadowsocks, some of which implements "table" encryption only, or even uses a "fixed [IV](https://en.wikipedia.org/wiki/Initialization_vector )" in encryption. Nowadays, we need to pay attention to socks-proxy software, when taking the web data back to our client, we need the proxy itself to keep confidential of our data (A large number of protocols does not support data encryption), so proxies are needed in our daily web browsing.

In addition, with the popularity of bypassing the firewall, GFW has become much more powerful. However, in addition to the early detection of traditional protocols (like HTTP and SSL) to block our web access, GFW is now likely to have enabled some ML-based [DPI](https://en.wikipedia.org/wiki/Deep_packet_inspection) (Deep Packet Detection), which will have more accurate identification to specific web traffic. We can see that the protocol itself comes toa strong feature. Fortunately, AgentX has reserved the protocol development interfaces for developers. To avoid traffic characteristics, AgentX provides a random port relay and a built-in random byte-padding wrapper which can wrap small-size data automatically (indeed it will cost some additional network traffic, but it also brings a much better performance).

As we all know, encryption is aiming to eliminate the features of the data, it is the process to make the ordered data "disorder". In contrast, masquerade provides a strong feature that exposes some fake features of the target to interference the judgment of GFW. In a word, AgentX not only provides encryption scheme but also supports an HTTP faker...

Finally, AgentX's concept is not to reproduce Shadowsocks, we interest more in providing a complete Socks based GFW bypassing solution. If you are a developer and interested in this, don't be hesitate, come on and join us!

## How to use AgentX

* Client

  * [Quick Start](https://github.com/ZhangJiupeng/AgentX/wiki/Quick-Start-Client) 
  * [Configuration](https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Client) 


* Server

  * [Quick Start](https://github.com/ZhangJiupeng/AgentX/wiki/Quick-Start-Server) 
  * [Configuration](https://github.com/ZhangJiupeng/AgentX/wiki/Configuration-Server)
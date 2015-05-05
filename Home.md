## AsterNET ARI Proxy Wiki
AsterNET ARI Proxy is a proxy for Asterisk ARI over a Service Bus like RabbitMQ. This proxy works with the message specification set out in the go-ari-proxy project.


### Message Specification
You can read more about the proxy message specification at: https://github.com/nvisibleinc/go-ari-library/wiki/Message-Format

### Proxy Control Protocol
Proposal for ARI Proxy Control over REST ([[APCoR|ARI Proxy Control Protocol (APCoR)]]). APCoR is designed to allow remote control of ARI Proxies, enabling features such as:
* Stasis application subscription
* Monitor active dialogues
* Config save/reload
* Proxy shutdown

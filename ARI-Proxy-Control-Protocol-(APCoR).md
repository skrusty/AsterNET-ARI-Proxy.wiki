## APCoR Overview
Proposal for ARI Proxy Control over REST (APCoR). APCoR is designed to allow remote control of ARI Proxies.

## Proposed Features
### Stasis Application Control
* Allow remote control of which Stasis applications the proxy is registered to
* Allow listing of applications the proxy is connected to

[[Read more|Applications-REST-API]]

### Monitor active dialogues
* Allow listing of active dialogues on the proxy
* Allow termination of dialogue from the proxy

[[Read more|Dialogues-REST-API]]

### Config save/reload
Controlling the configuration via APCoR's would allow the proxy controller to decide when stateful actions (adding or removing stasis applications) are committed back to the proxies configuration file. 

It would also allow for the proxy controller to be used for manually reloading the saved config file, where it may have been modified manually, for example where a configuration management tool is used.

* Allow config reload
* ? Allow ability to push changes back to config (e.g. registration of stasis applications)

### Proxy shutdown
* Allow termination of proxy (now and graceful)

## Implementation Guidelines 
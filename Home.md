Welcome to the jondobrowser-jondoswitcher wiki!  
This project builds jondoswitcher@jondos.de addon.  
jondoswitcher can switch among JonDo, Tor and no-proxy network upon request from user.  
It does this by enabling/disabling some addons in JonDoBrowser.
jondoswitcher also switch among preset/user-set proxy settings for different network.  
  
## Switching networks
### JonDo Network  
When JonDo network is selected, jondobutton, jondo-launcher are enabled, and torbutton, tor-launcher are disabled.  
jondo-launcher starts JAP at browser startup and terminates it at browser exit.  
### Tor Network  
When JonDo network is selected, torbutton, tor-launcher are enabled and jondobutton, jondo-launcher are disabled.  
tor-launcher start TOR at browser startup.  
### No-proxy (direct) Network  
When no-proxy network is selected, jondobutton is enabled and jondo-launcher, torbutton, tor-launcher are disabled.  
Neither JAP nor Tor are turned on automatically.  
  
## Changing Proxy Settings
### JonDo Network  
Http, Ftp, SSL proxy are all set as 127.0.0.1:4001.  
These are stored in `extensions.jondoswitcher.jondobutton.` branch of browser preferences.  
### Tor Network
Socks proxy 127.0.0.1:9150 is used.  
This is stored in `extensions.jondoswitcher.torbutton.` branch of browser preferences.
### No-proxy (direct) Network
By default, jondoswitcher clears all proxy settings in this network.  
When the user manually sets proxy settings, it will be saved before switching to JonDo/Tor network and restored upon switching back to No-proxy network.  
This is specifically designed for VPN/Proxy users as an alternative to JonDo/Tor network.  
Here is a list of missing features for various functionalities for a full desktop experience with Wayfire.
Please add more here when you notice some new things.

## Networking
* VPN activation fails via NetworkManager 

> (Error: "Failed to request VPN secrets #3: No agents were available for this request"). 
> It seems that e.g. gnome-shell provides some agent for NetworkManager that is not running with Wayfire. In GNOME the agent may be provided via network-manager-openvpn-gnome / network-manager-vpnc-gnome / network-manager-openconnect-gnome depending on the selected VPN solution. 
> It seems like there are missing a backend service for libsecret. It's either gnome-keyring-daemon or kwallet.

## Input

* Selected keyboard layout not applied (U.S. keyboard layout is set)




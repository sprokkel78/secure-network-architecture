# secure-network-architecture

![Screenshot](https://github.com/sprokkel78/secure-network-architecture/blob/main/secure-network-architecture.png)

The linux vpn gateway uses the router as gateway, the rest of the lan connected to the router uses the linux vpn servers ip address as gateway.

Upnp must be disabled on the router. No external open ports on the linux gateway!! Use netstat -pltn for an overview.

For secure access to your network from the outside, use MESHNET. (With NordVPN meshnet breaks the linux gateway to the lan (it's a bug) so you must use MESHNET on a different machine on the lan. With ssh-tunneling on the MESHNET machine you can access all your hardware on your lan.

Actually you need two linux vpn gateways connected to the router. One gateway with vpn is used as DNS server for all dns requests, another gateway with vpn is used as gateway for the rest of the traffic.  That way they can't return to your system based on dns requests. The second gateway is ip-based only.

Watch out for trojans, do your checksums on your downloads. Keep the repositories safe!

Use killswitch enabled in your VPN app on the linux vpn machine to disable non vpn traffic. No VPN , no Internet. 

Use VPN for 4G on your phone! 

To all software developers: Put your software checksums online!


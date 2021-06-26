

`wget https://git.io/wireguard -O wireguard-install.sh && bash wireguard-install.sh`


> Welcome to this WireGuard road warrior installer!

> I need to ask you a few questions before starting setup.

> You can use the default options and just press enter if you are ok with them.

> What IPv4 address should the WireGuard server use?
>      1) Your IPv4 address should show up here
>      2) other local IP
> IPv4 address [1]: 1

> What port do you want WireGuard listening to?
> Port [51820]: 51820

> Tell me a name for the first client.
> Client name [client]: client

> Which DNS do you want to use for this client?
>    1) Current system resolvers
>    2) 1.1.1.1
>    3) Google
>    4) OpenDNS
>    5) NTT
>    6) AdGuard
> DNS [1]: 2

> We are ready to set up your WireGuard server now.
> Press any key to continue...

# Start Wireguard

Wireguard should start automatically after you ran the script. If not you can check by
systemctl status wg-quick@wg0.service

Restart Wireguard services:
systemctl restart wg-quick@wg0.service

Pi-hole Setup

Note down Wireguard’s IP:

`ip a show dev wg0`
10.7.0.1/24 // note this address
Note down your default gateway IP address:

ip r | grep default
default via XXX.XXX.XXX.XXX dev eth0 onlink // note this address
Run this script:

`curl -sSL https://install.pi-hole.net | bash`

The following step is important, make sure to select wg0 as the interface

Choose the DNS provider Pi-hole will use.

This following step is important, make sure to choose no so we can assign our internal address which is 10.7.0.1.

Enter 10.7.0.1/24. This is the static address VPN will use to talk to Pi-hole

Enter the ipv4-gateway you noted down

# Test DNS settings

Run this script

host google.com 10.7.0.1

# Output from host google.com 10.7.0.1
google.com has address 172.217.0.46
google.com has IPv6 address 2607:f8b0:4005:80b::200e
google.com mail is handled by 10 aspmx.l.google.com.
google.com mail is handled by 20 alt1.aspmx.l.google.com.
google.com mail is handled by 30 alt2.aspmx.l.google.com.
google.com mail is handled by 40 alt3.aspmx.l.google.com.
google.com mail is handled by 50 alt4.aspmx.l.google.com.
Our Wireguard + Pi-hole still see google.com’s public IPs properly

This time run

host pagead2.googlesyndication.com

# Output from host pagead2.googlesyndication.com
pagead2.googlesyndication.com has address 0.0.0.0
pagead2.googlesyndication.com has IPv6 address ::
pagead2.googlesyndication.com is an alias for pagead46.l.doubleclick.net.
Pi-hole blocked pagead2.googlesyndication.com as the domain is in its blacklist.

Generate Wireguard Client Config File

Run bash wireguard-install.sh

# Configure Wireguard to use Pi-hole DNS

Edit your wireguard client conf file and update the DNS servers setting with Pi-hole internal address. In my case it is 10.7.0.1


Enter the ipv4-gateway you noted down

Test DNS settings

Run this script

host google.com 10.7.0.1

# Output from host google.com 10.7.0.1
google.com has address 172.217.0.46
google.com has IPv6 address 2607:f8b0:4005:80b::200e
google.com mail is handled by 10 aspmx.l.google.com.
google.com mail is handled by 20 alt1.aspmx.l.google.com.
google.com mail is handled by 30 alt2.aspmx.l.google.com.
google.com mail is handled by 40 alt3.aspmx.l.google.com.
google.com mail is handled by 50 alt4.aspmx.l.google.com.
Our Wireguard + Pi-hole still see google.com’s public IPs properly

This time run

host pagead2.googlesyndication.com

# Output from host pagead2.googlesyndication.com
pagead2.googlesyndication.com has address 0.0.0.0
pagead2.googlesyndication.com has IPv6 address ::
pagead2.googlesyndication.com is an alias for pagead46.l.doubleclick.net.
Pi-hole blocked pagead2.googlesyndication.com as the domain is in its blacklist.

Enter the ipv4-gateway you noted down

Test DNS settings

Run this script

host google.com 10.7.0.1

# Output from host google.com 10.7.0.1
google.com has address 172.217.0.46
google.com has IPv6 address 2607:f8b0:4005:80b::200e
google.com 
mail is handled by 10 aspmx.l.google.com.
google.com mail is handled by 20 alt1.aspmx.l.google.com.
google.com mail is handled by 30 alt2.aspmx.l.google.com.
google.com mail is handled by 40 alt3.aspmx.l.google.com.
google.com mail is handled by 50 alt4.aspmx.l.google.com.
Our Wireguard + Pi-hole still see google.com’s public IPs properly

This time run

host pagead2.googlesyndication.com

# Output from host pagead2.googlesyndication.com
pagead2.googlesyndication.com has address 0.0.0.0
pagead2.googlesyndication.com has IPv6 address ::
pagead2.googlesyndication.com is an alias for pagead46.l.doubleclick.net.
Pi-hole blocked pagead2.googlesyndication.com as the domain is in its blacklist.

Generate Wireguard Client Config File

Run bash wireguard-install.sh

Configure Wireguard to use Pi-hole DNS

Edit your wireguard client conf file and update the DNS servers setting with Pi-hole internal address. In my case it is 10.7.0.1


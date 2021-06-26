### Lightsail

attach a static IP to your instance

<img src="https://github.com/GrahamWheeler/aws-wireguard-pihole/blob/005485b5f54fa4b4e2c6183f1df83333d9cbf909/Screen%20Shot%202021-06-26%20at%2011.44.38%20AM.png" width="600">

Don't forget to forward port 51820 on your Lightsail Instance
```
Custom	UDP  51820   Any IPv4 address
```

### Wireguard

ssh on into your Lightsail

```
sudo -i
```
then
```
wget https://git.io/wireguard -O wireguard-install.sh && bash wireguard-install.sh
```
```
Welcome to this WireGuard road warrior installer!

I need to ask you a few questions before starting setup.

You can use the default options and just press enter if you are ok with them.

What IPv4 address should the WireGuard server use?
      1) Your IPv4 address should show up here
      2) other local IP
 IPv4 address [1]: 1

What port do you want WireGuard listening to?
Port [51820]: 51820

Tell me a name for the first client.
Client name [client]: client

Which DNS do you want to use for this client?
    1) Current system resolvers
    2) 1.1.1.1
    3) Google
    4) OpenDNS
    5) NTT
    6) AdGuard
DNS [1]: 2

We are ready to set up your WireGuard server now.
Press any key to continue...
```

unfortunately no option to use custom DNS yet we'll fix that later

Wireguard should've started automatically after you ran the script. You can confirm this with
```
systemctl status wg-quick@wg0.service
```

Restart Wireguard services with
```
systemctl restart wg-quick@wg0.service
```

### Pi-hole

Note down Wireguard’s IP
```
ip a show dev wg0
```
10.7.0.1/24 // note this address

Note down your default gateway IP address
```
ip r | grep default
```
default via XXX.XXX.XXX.XXX dev eth0 onlink // note this address


Run this script
```
curl -sSL https://install.pi-hole.net | bash
```
**select wg0 as the interface**

<img src="https://github.com/GrahamWheeler/aws-wireguard-pihole/blob/c27ee58c8c4040aceb50cefae89f4008e9107125/pihole-wireguard-2.webp" width="600">

Choose the DNS provider Pi-hole will use.


**choose no so we can assign our internal address which is 10.7.0.1.**

Enter 10.7.0.1/24. This is the static address VPN will use to talk to Pi-hole

Enter the ipv4-gateway you noted down

<img src="https://github.com/GrahamWheeler/aws-wireguard-pihole/blob/c06d7c2e6bfaf7b103c81195f4feabc18c8cd40a/pihole-wireguard-5.webp" width="600">


### Generate Wireguard Client Config File

Run
```
bash wireguard-install.sh
```

Configure Wireguard to use Pi-hole DNS

Edit your wireguard client conf file and update the DNS servers setting with Pi-hole internal address. In my case it is 10.7.0.1
```
vi /root/client.conf
```

Then you can run this to generate a QR code if loading onto a phone
```
grep -v '^#' /root/client.conf | qrencode -t ansiutf8
```
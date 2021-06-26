### Lightsail

Create a Ubuntu 20 instance

Setup keys for ssh

Attach a static IP to your instance

Forward port 51820 for WireGuard
```
Custom	UDP  51820   Any IPv4 address
```
<img src="https://github.com/GrahamWheeler/aws-wireguard-pihole/blob/a1d88c27bc9f8794547f76d8e71d1c0b6ad55382/Screen%20Shot%202021-06-26%20at%2011.47.21%20AM.png" width="500">

### Wireguard

ssh on into your Lightsail

```
sudo -i
```
then
```
wget https://git.io/wireguard -O wireguard-install.sh && bash wireguard-install.sh
```

You can use the default options and just press enter if you are ok with them. Unfortunately no option to enter a custom DNS server here. Just pick something for now. Because of this every time you create a client config you will have to manually edit the file to set the DNS to the pi-hole. So when it displays the first client config QR code at the end of this setup that will not have the pi-hole set as the DNS.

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


### Generating more Wireguard Client Config Files

Run
```
bash wireguard-install.sh
```

Remember to edit your wireguard client conf file and update the DNS servers setting with Pi-hole internal address. In my case it is 10.7.0.1
```
vi /root/client.conf
```

Then you can run this to generate a QR code if loading onto a phone
```
grep -v '^#' /root/client.conf | qrencode -t ansiutf8
```
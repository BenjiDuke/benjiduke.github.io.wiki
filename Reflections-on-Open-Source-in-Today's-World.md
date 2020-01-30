# Reflections on Open Source in Today's World

[Use Wireshark at the Linux Command Line with Tshark](https://opensource.com/article/20/1/wireshark-linux-tshark)

This article is by Gaurav Kamathe (Red Hat) and is about how to use the terminal utility for Wireshark, called Tshark.

Wireshark is an open source graphical user interface (GUI) tool for analyzing network traffic. With Tshark, you can use the Linux command line rather than a GUI to look at network traffic. This article shows how to use Tshark, starting by looking at all the network devices connected with the command:
`sudo tshark -D`

The guide then covers how to capture packets for a specific device found with the previous command:
`sudo tshark -i deviceName`

The output for each packet will show two IP addresses, which are the hosts exchanging the packet. An arrow shows the direction the packet is going. Next is the protocol being used by the packet (DNS, TCP, NTP, etc). To limit the amount of packets captured, use the option -c followed by a number. The guide also explains how to use nslookup (or the dig command) to find a domain name's IP address. Opensource.com is used in the example. Using
nslookup opensource.com, I can resolve the IP address for the website. I get 54.204.39.132. Using that, I can capture packets transferred from them to my computer using:
`sudo tshark -i myDevice host 54.204.39.132`

From another terminal, if I were to ping that IP address with
`ping -c 2 54.204.39.132`

Then I'll see that Tshark has captured 4 packets from those 2 pings. 2 requests, and 2 replies.

The article continues on to show how to use other options with Tshark, and explains the TCP handshake, and how encrypted traffic using TLS for HTTPS addresses uses more packets to set up a secure connection. This article was a nice first look at Wireshark, which I'm sure will become useful later for my network security course. 


[How Internet Security Works: TLS, SSL, and CA](https://opensource.com/article/19/11/internet-security-tls-ssl-certificate-authority)

This article is by Bryant Son (Red Hat, Correspondent) and deals with how internet security works by explaining the differences between HTTP and HTTPS, and explains the concept of Transport Layer Security(TLS), certificate authorities (CAs), and how they secure a website. From the artcle: The internet as we know it today is made up of six layers: physical, data, network, transport, security, and application. Security is considered a part of the application layer. This contains TLS and SSL, the cryptographic protocols which ensure secure comminication between the application and the end user.

From what I could gather, the CAs are the vendors that issue the TLS/SSL certificates to websites in order to secure those websites. There is a way to self sign a certificate, and a number of open source tools to generate a certificate, but it is emphasized that this should be used as an option for developing and testing, not for the production stage. The article contained links to more in-depth discussions of how TLS works through a set of public and private keys, which may be worth reading later.
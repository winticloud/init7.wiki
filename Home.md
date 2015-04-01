# Init7 Anbindung mit einem Ubiquity EdgeRouter Lite 3 (ERL3)
## Die benötigte Hardware
Da es zur Zeit (Februar 2015) für Private noch keine bezahlbare Hardware gibt welche idealerweise ein SFP aufnimmt, einen Gigabit Ethernet Anschluss hat und zugleich noch ein WLAN Router mit AC Standard ist, muss man sich wohl oder übel mit mehreren Einzelkomponennten behelfen.
* Bidirektionales Simplex SFP, LX/LC Tranceiver (Unterstützt bidirektionale WDM-Technik, benutzt einen einzigen Faserstrang TX: 1310nm / RX: 1550nm)
* Singlemode Glasfaserpatchkabel (Lightwin LC-LC/APC 3m Singlemode, Simplex, OS2, 9/125µm LWL-Patchkabel, 1x APC-Schliff)
* Mediakonverter 1000BASE-SX/LX/LH Glasfaser zu 1000Base-T-Kupfermedien
* Router mit 1 Gig LAN to WAN Durchsatz. Wer nur mit IPv4 kommunizieren will ist z.B. mit den Netgear R7000 Nighthawk, ac1300/n600 gut bedient da er gleich noch einen AC WLAN access Point integriert hat. Wer jedoch mit IPv6 experimentieren möchte, sollte einen Router berücksichtigen, der die Prefix Delegation (PD) beherrscht. Ich bevorzuge deshalb den [Ubiquiti Edge Router Lite 3](https://www.ubnt.com/edgemax/edgerouter-lite/)

Ich habe mit dem [Spezial Fiber7 Bundle bei Digitec.ch](https://www.digitec.ch/de/s1/product/fiber7-hardwarebundle-3m-glasfaserkabel-netzwerk-zubehoer-2759248) sehr gute Erfahrungen gemacht.

## Die Init7 ipv4 und ipv6 DNS Server
    ns1.init7.net. 3600 IN A 213.144.129.2
    ns1.init7.net. 3600 IN AAAA 2001:1620:2777::2
    ns2.init7.net. 3600 IN A 212.55.195.90
    ns2.init7.net. 3600 IN AAAA 2001:8a8:21:4::2
    ns4.init7.net. 3600 IN A 213.144.137.198
    ns4.init7.net. 3600 IN AAAA 2001:1620:2777:1a::198

## Setzen von generellen Firewall Parametern
    set firewall all-ping disable
    set firewall broadcast-ping disable
    set firewall ipv6-receive-redirects disable
    set firewall ipv6-src-route disable
    set firewall ip-src-route disable
    set firewall log-martians enable
    set firewall receive-redirects disable
    set firewall send-redirects enable
    set firewall source-validation disable
    set firewall syn-cookies enable
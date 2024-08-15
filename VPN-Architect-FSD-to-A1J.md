```mermaid

sankey-beta

%% Source,Target,value
FSD,Stormfiber,40
FSD,Nayatel,50
Stormfiber,OVH (A1j/VPN),30
Stormfiber,WWW,10
Nayatel,OVH (A1j/VPN),40
Nayatel,WWW,10
OVH (A1j/VPN),WWW,250
OVH (A1j/VPN),BlueBox,250
BlueBox,A1J,50
BlueBox,WWW,50

```

Traffic flow from FSD
* Two connection at FSD 40 and 50 = 90MB total
* Traffic to web is direct, not through VPN and depending on how much direct web traffic there is, the remaining traffic is available for VPN
* OVH VPN has 500MB connection which is shared by a1jewellers and vpn
* A1j BlueBox ISP has 100MB bandwidth and I am assuming it is shared 50:50 between web and vpn
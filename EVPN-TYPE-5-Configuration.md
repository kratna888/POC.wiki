https://www.juniper.net/documentation/en_US/release-independent/solutions/information-products/pathway-pages/solutions/evpn-type5-configuring.pdf

QFX10k-1
 
TYPE5 {
    instance-type vrf;
    interface irb.100;
    interface lo0.1;
    route-distinguisher 10.10.10.70:5000;
    vrf-target target:300:5000;
   
    protocols {
        evpn {
            ip-prefix-routes {
                advertise direct-nexthop;
                encapsulation vxlan;
                vni 5000;
               
            }
        }
    }
}
 
QFX10k-2
 
labroot@DC2RTC020# show routing-instances
TYPE5 {
    instance-type vrf;
    interface irb.400;
    interface lo0.1;
    route-distinguisher 10.10.10.26:5000;
    vrf-target target:300:5000;
   
    protocols {
        evpn {
            ip-prefix-routes {
                advertise direct-nexthop;
                encapsulation vxlan;
                vni 5000;
               
            }
        }
    }
}
 
I am able to receive EVPN type5 routes :
 
abroot@gQFX10k_1# run show bgp summary
Groups: 1 Peers: 1 Down peers: 0
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
bgp.evpn.0
                       2          2          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
10.10.10.26             300        683        689       0       0     5:04:47 Establ
  bgp.evpn.0: 2/2/2/0
  TYPE5.evpn.0: 1/1/1/0
  default-switch.evpn.0: 1/1/1/0
  __default_evpn__.evpn.0: 0/0/0/0
 
labroot@QFX10k_1# run show route table TYPE5.evpn.0
 
TYPE5.evpn.0: 2 destinations, 2 routes (2 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both
 
5:10.10.10.26:5000::0::192.168.0.0::24/304
                   *[BGP/170] 02:22:40, localpref 100, from 10.10.10.26
                      AS path: I, validation-state: unverified
                    > to 10.0.0.2 via et-0/0/16.0
5:10.10.10.70:5000::0::192.168.1.0::24/304
                   *[EVPN/170] 02:53:14
                      Indirect
 
{master:0}[edit]
labroot@QFX10k_1# run show evpn ip-prefix-database extensive
L3 context: TYPE5
 
IPv4->EVPN Exported Prefixes
 
Prefix: 192.168.1.0/24
  EVPN route status: Created
  Change flags: 0x0
  Advertisement mode: Direct nexthop
  Encapsulation: VXLAN
  VNI: 5000
  Router MAC: 54:4b:8c:d1:24:32
 
EVPN->IPv4 Imported Prefixes
 
Prefix: 192.168.0.0/24, Ethernet tag: 0
  Change flags: 0x0
  Remote advertisements:
    Route Distinguisher: 10.10.10.26:5000
      VNI: 5000
      Router MAC: 80:ac:ac:7f:7a:7c
      BGP nexthop address: 10.10.10.26
      IP route status: Created
 
{master:0}[edit]
labroot@QFX10k_1# run show evpn l3-context
L3 context                      Type  Adv      Encap  VNI/Label  Router MAC/GW intf
TYPE5                           Cfg   Direct   VXLAN  5000       54:4b:8c:d1:24:32
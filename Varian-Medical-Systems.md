topology is:
QFX10k’s at the Spine

QFX5110’s at the leaf <<< These are the L3-VXLAN gateways  - does this not require EVPN-TYPE5 Routing ? - Which QFX version supports this ? Contrail 5.0.1 

QFX10k’s have a default-route in their ‘EDGE’ routing-table (pointing to an upstream MX) - Does this mean 

EVPN instance 

QFX10k’s leak this default route into the EVPN/VXLAN domain using a type-5 route

CFM/CEM has a solid play with their DC rollout-automation, and then eventually with AWS/Azure endpoints as well.
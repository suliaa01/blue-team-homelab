# Diagrams

Network diagrams are written in Graphviz so they live as code next to the docs.

| File | Shows |
|---|---|
| `l1-physical.dot` | Physical cabling: ISP, firewall, switch, trunks, and access links |
| `l3-logical.dot` | Subnets, VLANs, trust zones, gateway, and VPN paths |

To rebuild after editing:

```
dot -Tpng -Gdpi=160 l1-physical.dot -o l1-physical.png
dot -Tpng -Gdpi=160 l3-logical.dot -o l3-logical.png
```

[![Yahel Gafny — Network Engineer · Open my interactive portfolio](banner.png)](https://www.yahelgafny.com/)

## Enterprise Campus & WAN

I built a multi-site network in EVE-NG to explore how traffic moves between branch offices and headquarters. In the interactive lab, you can follow a packet through the network, inspect individual devices, and investigate a missing VPN route.

**[Explore the 3D topology](https://www.yahelgafny.com/)** · [Open the lab repository](https://github.com/YahelGafny/enterprise-campus-wan) · [Connect on LinkedIn](https://www.linkedin.com/in/yahel-gafny/)

### Inside the lab

| Area | What I worked on |
| --- | --- |
| Campus redundancy | HSRP for gateway failover, Rapid STP for loop prevention, and LACP between core switches |
| Branch routing | OSPF and EIGRP redistribution with prefix lists and route maps to control which routes cross the boundary |
| Provider WAN | MPLS L3VPN with VRFs and MP-BGP to carry customer routes across the provider core |

### From lab to evidence

**V1 · Documented** — Review the [33 device configurations](https://github.com/YahelGafny/enterprise-campus-wan/tree/main/configs) and compare the [connectivity test results](https://github.com/YahelGafny/enterprise-campus-wan/blob/main/connectivity-matrix.csv) with the intended paths.

**V2 · In progress** — The interactive topology shows the expanded MPLS core and a second customer. I’ve configured the DMVPN tunnels. My next steps are to configure IKE and IPsec, verify encryption, and test WAN failover.

---

**Certifications** · Cisco CCNA · AWS Certified Cloud Practitioner  
**Currently studying** · Cisco ENARSI and the DevNet & AI program at IITC

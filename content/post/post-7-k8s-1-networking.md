---
title:       "Mental Model of Kubernetes Networking"
subtitle:    ""
description: ""
date:        2026-08-13
author:      ""
image:       ""
tags:        ["kubernetes", "networking", "cloud computing"]
categories:  ["Tech" ]
---

This article explains roughly how traffic are forwarded in a k8s cluster in different scenarios.

## Pod-Pod Forwarding
Assume `pod1` in host `nodeA` is sending a packet to `pod2` in host `nodeB`. Roughly, the packet will go as below.

```
| pod1 10.244.1.5 | --(veth pair)--> | nodeA stack(enc) | --(phy network)--> | nodeB stack(dec) | --(veth pair)--> | pod2 10.244.2.8 |
```

In `nodeA`'s kernel stack, it checks if the packet's dst ip is within this node. if yes, then forward it directly to the correspoinding veth interface. If no, it writes the packet to the physical NIC interface in hope that the physical network can forward the packet to the expected `nodeB`. It's the CNI plugins that reimplement each node's dataplane and make sure the pod packets are routed to the correct nodes and finally target pods.

Common-used CNIs like `Calico`,`Cilium` etc use VXLAN encapsulation technology to forward the pod packets to the correct nodes. Basically it wraps a pod packet in another UDP packet with outer dst ip set as `nodeB`'s IP, then the UDP packet is routed to `nodeB` over the physical network as normal packets. After receiving the UDP packet, `nodeB`s stack decapsulates it and sends the original pod packet to `pod2`.


## Pod-Service Forwarding
Assume `pod1` in host `nodeA` is sending a request to a ClusterIP Service named `svcXYZ`. Capitalized `Service` is reserved for the predefined service resource in a cluster.

Query CoreNDS to get clusterip:
```
                    svcXYZ
| pod1 10.244.1.5 | ------> | CoreDNS |
                    <------
            clusterip: 10.245.2.8
```

Send packets to clusterip:
```
| pod1 10.244.1.5 | ---> | nodeA rewriting clusterip to pod ip | ---> | Pod-Pod forwarding |
```

Each pod has coredns ip in its `/etc/resolv.conf`. The application in `pod1` first queries the cluster DNS to get the clusterip of the Service it wants to request. After getting the clusterip, it sends packets to the clusterip. The packets arrive at the node's stack and are intercepted, more importantly, their dst ip are rewritten to one of the pods' ip behind the service.

It's the `kube-proxy` that watches Services from the api server and configures each node to intercept and rewrite packets' ip.

## Client-Ingress Forwarding
Assume an external `client` is requesting a domain `abc.com/xyz` and this domain is bound to a Service in the cluster.

```
| client | ---> | loadbalancer | ---> | any nodeport | ---> | ingress controller pod | ---> | Pod-Service forwarding |
```

A loadbalancer rewrites the incoming packets' dst ip and port to a cluster node ip and a specified nodeport that is associated with an ingress. Then the packets arrive at a node on the specific nodeport and are rewritten to the clusterip of the ingress controller and forwarded to a ingress controller pod as in Pod-Service forwarding. (Usually in practical implementation, here can do a shortcut and rewrite directly to a controller pod ip.) The packets then arrive a ingress controller pod and are dispatched to a clusterip according to the ingress's `spec.rules`. After here, the packets are forwarded as in Pod-Service forwarding.

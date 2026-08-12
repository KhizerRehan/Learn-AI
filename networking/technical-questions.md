# Containerlab — Technical Questions

A set of questions to test and deepen your understanding of containerlab,
organized by level.

## Beginner — concepts & basics

1. What is the difference between a **kind**, an **image**, and a **node** in a topology file?
2. Why can't `docker-compose` build network lab topologies the way containerlab does?
3. What does the `links:` section define, and what is the `endpoints` format (`srl:e1-1`)?
4. What's the difference between a **container kind** and a **VM kind**? Why do VM kinds need vrnetlab?
5. What naming convention does containerlab use for the running container of a node (e.g. `clab-<lab>-<node>`)?

## Intermediate — topology & lifecycle

6. How does containerlab create the virtual "wire" between two nodes under the hood (hint: `veth` pairs / Linux network namespaces)?
7. What's the difference between `deploy`, `destroy`, `redeploy`, and `save`?
8. How would you define a **3-tier CLOS fabric** (leaf/spine) — manually vs using `generate`?
9. What is a **startup-config**, and how do you preload a node's configuration at boot?
10. How do `kinds`-level defaults differ from `node`-level settings, and how does inheritance/override work?
11. How does containerlab provision **TLS certificates** automatically, and when would you need a custom CA?

## Advanced — networking & internals

12. How is the **management network** set up, and how do nodes get their management IPs (the `clab` Docker bridge)?
13. How would you connect a lab node to a **physical interface** or an external bridge on the host?
14. How do you simulate **link impairments** (delay, jitter, packet loss) using `netem`?
15. What is **Clabernetes**, and how does it let containerlab topologies run across a Kubernetes cluster?
16. How would you capture packets on a link and pipe them into **Wireshark** live?
17. How does the **vrnetlab integration** wrap a full VM inside a container, and what are the resource trade-offs?

## Practical / scenario-based

18. You deploy a Nokia + Arista lab but they won't form a BGP session. What's your **troubleshooting sequence**?
19. How would you run a containerlab topology inside a **CI pipeline** (GitHub Actions) to test a config change automatically?
20. The Arista cEOS image isn't pulling automatically like Nokia SR Linux. **Why**, and how do you fix it?
21. How would you scale a lab to **50 nodes** without writing each one by hand?
22. A teammate needs to reproduce your exact lab. What files do you share, and what must they install?

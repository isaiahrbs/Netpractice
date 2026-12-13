# NetPractice

My solutions to NetPractice, a set of ten networking exercises about IPv4 addressing, subnetting and routing.

![42 Lausanne](https://img.shields.io/badge/42-Lausanne-black?style=flat) ![Networking](https://img.shields.io/badge/topic-TCP%2FIP-informational?style=flat)

## Overview

NetPractice is a browser-based training tool provided by 42. Each level shows a small network diagram (hosts, switches, routers, sometimes the Internet) with some fields left empty or wrong. The goal is to fill in IP addresses, subnet masks and routing table entries so that every required connection works. Levels are generated per student login, so the exact addresses differ from one student to another.

This repository contains the exported configuration for each level (`level1.json` to `level10.json`), as produced by the tool's "Get my config" button.

## What the levels cover

| Levels | Topic |
|---|---|
| 1 - 2 | Putting two hosts on the same network: matching network part, valid host addresses, masks like `255.255.255.224` |
| 3 - 4 | Several hosts on a switch, and a router interface on the same subnet; reserved network and broadcast addresses |
| 5 - 6 | Routing tables: `default` / `0.0.0.0/0` routes, next-hop gateways, a route back from the Internet |
| 7 | Two routers linked by a `/30` point-to-point network, private range `10.0.0.0/8` |
| 8 - 10 | Several subnets carved from one block without overlap, multiple routers, Internet routes that must cover the right ranges |

## Concepts practised

- IPv4 addresses and the split between network and host bits
- Subnet masks in both forms (`255.255.255.240` and `/28`), and computing network and broadcast addresses
- Subnetting a single block into non-overlapping ranges
- Private address ranges (RFC 1918) and why they are not routed on the Internet
- Routing tables: destination, next hop, default route
- The role of switches (same network) vs routers (between networks)

## Files

```
.
├── level1.json ... level10.json   # exported solutions, one per level
└── net_practice/                  # the 42 training interface (HTML/JS)
```

## How to use

Open `net_practice/index.html` in a browser and enter a login to generate the levels. Fill in the fields, then click "Check again" to see which goals are reached. "Get my config" downloads the current answers as `levelN.json`; these exports are what was submitted for evaluation. Since levels depend on the login, the JSON files only match the levels generated for my login.

## What I learned

- Subnet arithmetic done by hand, quickly: block sizes, valid host ranges, and spotting overlapping networks.
- Debugging connectivity by following a packet hop by hop and checking both the outgoing and the return route.
- That most "network is down" problems are a wrong mask or a missing route, not a broken cable.

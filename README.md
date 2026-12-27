<h1 align="center">Proxmox Ve 8 - Open Source Server Virtualization on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Proxmox Ve 8, KVM virtual machines, LXC containers, home lab clustering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Proxmox Ve 8 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Run the Setup</h2>

<p align="center">
  <a href="https://alanjones490.github.io/proxmox-ve-8/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance infrastructure consultant who has run Proxmox VE 8 for about three years, mostly building small clusters for clients and rebuilding home lab stacks on spare x86 hardware.

## Opening question

> Q: What does a normal week with Proxmox VE 8 actually look like for you?

Most days start in the web GUI checking the node summary and task log. I spin up an LXC container for a quick service test, then snapshot a KVM guest before touching its disk config. The API and CLI do the repetitive parts while the GUI handles the diagnosis.

## On the workflow

> Q: How do you start a new project on Proxmox VE 8?

I create the LXC container against a local storage pool, set the rootfs size, and attach it to a bridge with a static address. Templates keep it fast. No ISO mount, no installer screens, and the container is reachable in under two minutes.
​
> Q: What does the middle of a working session look like?

I live in the node task log and the guest console. When something misbehaves I take a snapshot first, poke at the config, and roll back if it gets worse. The replication status panel tells me whether the second node is still in sync.
​
> Q: How do you finish or hand off a project?

I run a vzdump backup to a PBS datastore, export the guest config, and write the cluster notes into the description field of each resource. Clients get a short restore procedure rather than a lecture. The backup job log is the proof.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Snapshots | Keep shallow, not a backup |
| HA | Worth learning early |
| Containers | Overrated for stateful apps |
| Clustering | Best kept at defaults |
| GUI | Skip it for automation |

## Closing question

> Q: What would you tell someone starting with Proxmox VE 8 today?

Set up a vzdump job to a separate datastore on day one, before you build anything you care about. Everything else can be learned by breaking it. A working restore path is the only thing that makes the rest of the platform safe to experiment with.
​
## Notes

Proxmox VE is a trademark of Proxmox Server Solutions GmbH. This page is an independent write-up and is not affiliated with or endorsed by the vendor. Version details can change between releases.

<!-- m:8371281e82 -->

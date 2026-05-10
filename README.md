<h1>hey, i'm harry 👋</h1>

<p>
  Linux Configuration Specialist by day, self-hoster and side-project builder by night. Based in the UK 🇬🇧
</p>

<p>
  <a href="https://voyagetrail.app"><img alt="VoyageTrail" src="https://img.shields.io/badge/-VoyageTrail-0ea5e9?style=flat-square&logo=anchor&logoColor=white"></a>
  <a href="https://github.com/harryflynn?tab=repositories"><img alt="Repos" src="https://img.shields.io/badge/-repos-181717?style=flat-square&logo=github&logoColor=white"></a>
</p>

---

### 💻 day job

Linux Configuration Specialist at [VoCoVo](https://vocovo.com) — building and using the Linux infrastructure that underpins in-store retail communication hardware deployed across thousands of sites worldwide.

---

### 🚢 VoyageTrail

[**voyagetrail.app**](https://voyagetrail.app) — a cruise tracking app powered by real AIS satellite data. Currently in closed beta.

The pitch: there's [Flighty](https://flighty.com) for flights and plenty of options for shipping freight, but nothing built specifically for cruise passengers and enthusiasts who want to follow ships properly. VoyageTrail fills that gap — live GPS tracking, historical voyage routes, port call history, and itinerary context, all in one place.

**The stack (generic)**

- **Frontend** — modern JS framework deployed on edge infrastructure
- **Backend** — lightweight self-hostable BaaS, extended with custom logic
- **Data** — third-party AIS satellite provider, normalised against UN/LOCODE
- **Email / support / status** — best-in-class managed services for transactional mail, customer support, and status reporting
- **Infra** — staging in my home lab, production on the edge

**What I've built solo**

Custom port-matching against UN/LOCODE, a UK sole trader entity for white-labelling deals, beta tester onboarding, branding, the support stack from scratch, and all the unglamorous bits — billing, terms of service, marketing copy. It's been a crash course in everything outside the engineering work.

---

### 🏠 home lab

A small but properly-architected production environment I run from home. It's where I prototype anything I want to take to work, break things on purpose, and host my side projects.

**Hardware**

| Node | Spec | Role |
|---|---|---|
| pve01 | Custom build | Proxmox VE — primary compute node (LXCs, VMs) |
| pve02 | Custom build | Proxmox VE — secondary compute / HA failover |
| nas01 | HP MicroServer Gen10 | TrueNAS Scale — bulk storage & backup target |

**What runs on it**

- **Virtualisation** — Proxmox VE cluster, ZFS-on-root, automatic snapshots, scheduled replication between nodes
- **Storage** — TrueNAS Scale serving NFS/SMB to the Proxmox nodes; nightly ZFS snapshots; offsite backup
- **Networking** — tunnel-based ingress for public-facing services so nothing's port-forwarded
- **CI/CD** — self-hosted GitLab + GitHub Actions runners, provisioned into Proxmox LXCs via a bash script
- **Apps** — game server panel, the *arr stack, Jellyfin, Overseerr, plus VoyageTrail's staging environment

**Why it matters**

It's deliberately built like a small production setup: infrastructure-as-code where it counts, monitoring on what's important, backups tested on a schedule, and a clear separation between "experimental" and "things my partner will be annoyed about if they break." Most of what I learn here ends up paying back at work — and self-hosting has been a personal passion long before it was part of the day job.

---

### 🧰 stack i reach for

```
Languages   →  Bash, Python, TypeScript, Svelte
Infra       →  Proxmox, Docker, Kubernetes, Ansible
Storage     →  ZFS, TrueNAS
Daily OS    →  CachyOS (Arch + KDE Plasma 6) — left Windows behind
```

### 🌍 outside the terminal

A bit of a sim-hardware enthusiast — full HOTAS sim pit with dual joysticks, a stream-deck-style touchscreen, and head tracking. PC gaming covers most genres but flight/space sims are the recurring weakness.

Cruising is the other big one — somewhere between hobby and obsession depending who you ask. It's what got VoyageTrail started in the first place: I wanted something like Flighty, but for ships, and nobody had built it.

When I'm not in front of a screen, usually somewhere with a view and a coffee.

---

<sub>↳ if you found something here useful, a ⭐ goes a long way.</sub>

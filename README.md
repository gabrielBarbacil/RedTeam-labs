# RedTeam-labs

Personal repository documenting my offensive security learning path — writeups, methodology notes, and tooling references built up as I progress toward red team operations.

This repo is actively growing. No fluff, no filler — only content I've actually worked through.

---

## Certifications

| Cert | Issuer | Status |
|------|--------|--------|
| CompTIA Security+ | CompTIA | ✅ Verified |
| CompTIA PenTest+ | CompTIA | ✅ Verified |
| eJPT | INE / eLearnSecurity | ✅ Verified |
| CRTP | Altered Security | 🔄 In progress |

---

## Repository Structure

```
RedTeam-labs/
├── writeups/
│   ├── GOAD-MINILAB/
│   ├── tryhackme/
│   └── hackthebox/
├── methodology/
│   └── pentest-checklist.md
└── README.md
```

---

## Writeups

Machines documented with full methodology: recon → foothold → privilege escalation → lessons learned.

- **[GOAD MINILAB — Self-Hosted AD Lab](writeups/GOAD-MINILAB/GOAD-MINILAB-writeup.md)** — full domain compromise starting from an anonymous RPC session, through lateral movement and in-memory credential harvesting, to Domain Admin on the DC.

---

## Methodology

Notes on pentesting workflow built from practice, not theory.

---

## Current Focus

Preparing for the **CRTP (Certified Red Team Professional)** certification, specializing in Active Directory / Red Team infrastructure attacks.

Practicing on a self-hosted **GOAD MINILAB** environment (VirtualBox, built and troubleshot from scratch — WSL, Hyper-V/VirtualBox conflicts, and all), attacking from a dedicated Kali VM. Weekly goal: one report-style writeup added to this repo.

- Self-hosted lab: **GOAD MINILAB** (Orange Cyberdefense) — enumeration, credential harvesting, lateral movement, pass-the-hash
- [TryHackMe](https://tryhackme.com/p/xXbanditXx) — free AD-focused rooms: Attacktive Directory, VulnNet: Roasted, AD Certificate Templates
- Reference material: ired.team, hackndo

Timeline: CRTP exam target — Q1 2027.

---

## Profiles

[![TryHackMe](https://img.shields.io/badge/TryHackMe-xXbanditXx-red?style=flat-square&logo=tryhackme)](https://tryhackme.com/p/xXbanditXx)
[![HackTheBox](https://img.shields.io/badge/HackTheBox-profile-9fef00?style=flat-square&logo=hackthebox&logoColor=black)](https://app.hackthebox.com/users/2476444)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gabriel%20Barbacil-0077b5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/gabrielbarbacil/)

---

*Last updated: December 2026*


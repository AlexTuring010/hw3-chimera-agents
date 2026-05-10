# cybersec-hw3-chimera-agents

Team write-up and automation for the **HACKINTRO 2025 Attack-Defense CTF** — a 48-hour competition run as the capstone of the *Introduction to Computer Security* class at the University of Athens (Department of Informatics & Telecommunications).

This is the final piece of a five-repo cybersecurity coursework cluster — see [the rest of the sequence](#sequence) at the bottom.

## The competition

- 48 hours, 16 teams, 6 per team max.
- Each team gets an identical Linux box with a set of intentionally-vulnerable services they must **defend**, plus network access to every other team's box for **attack**.
- 15-minute scoring windows: flags rotate per window. Points for submitted enemy flags; penalties for losing your own; large rewards for keeping your services SLA-clean.
- Modeled after a simplified [DEF CON CTF](https://en.wikipedia.org/wiki/DEF_CON).

## Team — Chimera Agents (team03)

Six contributors:

- [Alex Gkiafis](https://github.com/AlexTuring010) — me
- [Orfeas Iliadis](https://github.com/DrCeem)
- [Theodoros Moraitis](https://github.com/sdi2000150)
- [Konstantinos Roussos](https://github.com/sdi1800166)
- [Emil Bantak](https://github.com/EmilBa122)
- [Pierro Zachareas](https://github.com/plerros)

## What's in this repo

- **[`writeup.md`](writeup.md)** — the substantive artifact (~50 KB, **written in Greek**). Covers:
  - **Service exploits**: `pwnazon` (path-traversal, cookie backdoor, login bypass, potential XSS), `bananananana`, `auth`, `mapflix` (format-string), `racehorse`. The one we couldn't crack: `powerball`.
  - **Service patches**: how we hardened our own copy of each service against the attacks we'd just used on others.
  - **Wireshark forensics**: passive analysis of `.pcap` traffic to identify which exploits other teams were throwing at us.
  - **Automation**: how we scripted exploit-and-submit loops across all 15 enemy IPs.
  - **Strategy and division of labor** for a 48-hour event.
  - Lessons learned.

- **[`scripts/`](scripts/)** — the bash automation referenced in the write-up. One script per exploited service plus orchestration. Each loops over enemy IPs, exploits the service, extracts the flag, and POSTs it to the scoring API.

## Running the scripts

The scripts use `${API_KEY}` from your environment for the scoring-API Bearer token:

```bash
export API_KEY="your-team-api-key"
./scripts/auth.sh
```

Team-specific VPN configs, the SSH key for our team box, and the literal API token have been removed from the public repo (they were checked in during the competition for team-internal sharing — see the secrets-scrub note below).

## A note on secrets

This repo was made public after the class ended. Per professional hygiene, the following have been removed:

- Six teammates' OpenVPN configs (`VPN-keys/*.ovpn`)
- The team SSH private key (`ssh-team03`)
- The team's scoring-API token (formerly `api_key`, now read from environment in scripts)

The CTF infrastructure is decommissioned, so the credentials are dead — but leaving them visible would have been poor form regardless. `.gitignore` is now set to refuse them on re-introduction.

## License

[MIT](LICENSE) — applies to my own work in this repo (writeups, scripts, exploits). Team-co-authored content (`writeup.md`) retains its co-authors' rights.

## Sequence

This repo is the capstone of a five-piece cybersecurity coursework cluster:

1. [cybersec-bn0](https://github.com/AlexTuring010/cybersec-bn0) — class warm-up
2. [cybersec-hw0](https://github.com/AlexTuring010/cybersec-hw0) — homework 0
3. [cybersec-hw1](https://github.com/AlexTuring010/cybersec-hw1) — homework 1
4. [cybersec-hw2](https://github.com/AlexTuring010/cybersec-hw2) — homework 2
5. **cybersec-hw3-chimera-agents** *(you are here)* — team CTF capstone

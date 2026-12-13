# Rookie Recon

<img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.hdwallpapers.in%2Fdownload%2Fsombra_overwatch_artwork_4k-2560x1440.jpg&f=1&nofb=1&ipt=ea32ef789d7b645ce58b1517b20fa9f807f2cc0bd8a5bf8d629eeb88c824c3e3" alt="sombra" width="500" height="300">

**Welcome to Level 2: Rookie Recon!**  
This phase focuses on *reconnaissance* — the art of gathering information about your target using open-source tools and passive techniques before attempting any active engagement.

---

## 🌐 [1. OSINT Basics (Open Source Intelligence)](https://claudiaslibrary.notion.site/OSINT-12c19f756832804ab975c4a01cfbdbfb)
- What is OSINT?
- Why reconnaissance matters in ethical hacking
- Legal & ethical considerations
- Types of intel: people, companies, websites, infrastructure
- Real-world examples

---

## 🔎 [2. Domain & Network Reconnaissance](https://claudiaslibrary.notion.site/DNS-Lookups-12e19f756832806187beea71bcf4e4d6)
### WHOIS Lookups
- Understand domain registration info
- Tools:
  - `whois`
  - [Whoxy](https://www.whoxy.com/)
  - [ICANN Lookup](https://lookup.icann.org/)

### DNS Enumeration
- Discover subdomains, mail servers, and name servers
- Tools:
  - `nslookup`
  - `dig`
  - `host`
  - `dnsenum`
  - `Fierce`

### IP Lookup
- Reverse DNS
- Geolocation
- ASN info

---

## 🗺️ [3. Host & Network Scanning](https://claudiaslibrary.notion.site/Nmap-13219f75683280f9b8e5de02ed1090f2)
### Nmap Basics
- Port scanning: TCP vs UDP
- Service detection (`-sV`)
- OS detection (`-O`)
- Stealth scanning (`-sS`)
- Intro to NSE (Nmap Scripting Engine)

### Banner Grabbing
- Reveal service info using:
  - `netcat`
  - `telnet`
  - `curl`

---

## ⚙️ 4. Recon Tools Overview
- 🛠️ [`theHarvester`](https://github.com/laramies/theHarvester)
- 🕵️‍♂️ [`Recon-ng`](https://github.com/lanmaster53/recon-ng)
- 🧠 [`SpiderFoot`](https://github.com/smicallef/spiderfoot)
- 🌐 [`Shodan`](https://www.shodan.io/)
- 🔎 [`Censys`](https://censys.io/)
- 🌍 [`Amass`](https://github.com/owasp-amass/amass)
- 🧬 [`Maltego`](https://www.maltego.com/)

---

## 👥 5. People & Organization Footprinting
- Email & username discovery
- Useful tools:
  - [Hunter.io](https://hunter.io)
  - [HaveIBeenPwned](https://haveibeenpwned.com)
  - [Pipl](https://pipl.com) *(some features paid)*
  - [UserSearch](https://usersearch.com/) - Username, email and phone research with premium data sources integrated in one platform. Some username searches need no account; full access requires an account and premium data is paid. Corroborate matches before associating accounts with a person.
- LinkedIn scraping & employee discovery
- Social media recon
- Google Dorking for specific info
- Building a digital footprint

---

## ⚖️ 6. Manual vs Automated Recon
- Why automation isn't everything
- How human intuition improves results
- When to go manual and verify

---

## 🧪 7. Practical Labs
- 🎓 [TryHackMe – OSINT Basics](https://tryhackme.com/room/osint)
- 🎓 [TryHackMe – Intro to Recon](https://tryhackme.com/room/introtorecon)
- 🧩 Hack The Box recon-focused machines
- 🕵️‍♀️ CTFs (e.g. OSINT Dojo, Trace Labs)

---

## 📚 8. Resources & Further Learning
- [SOCMIntelligence](https://github.com/ClaudiasLibrary/SOCMIntelligence)
- [OSINT Framework](https://osintframework.com/)
- [Awesome-OSINT GitHub List](https://github.com/jivoi/awesome-osint)
- [Pentest Bookmarks (by PayloadAllTheThings)](https://github.com/swisskyrepo/PayloadsAllTheThings)

---

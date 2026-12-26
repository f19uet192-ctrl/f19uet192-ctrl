# Muhammad Zain

### Cyber Security Student and Enthusiast · UET Lahore

I am a 4th-semester Cyber Security student at the University of Engineering and Technology, Lahore. I am interested in how systems get attacked, how those attacks are detected, and how better design prevents them. This profile is where I document my labs, coursework and projects as I move through the degree.

| | |
|---|---|
| **Education** | Cyber Security, UET Lahore (4th semester) |
| **Skills** | Penetration testing, ethical (white-hat) hacking |
| **Focus** | Web security, network security, defensive monitoring |
| **Also exploring** | Where machine learning meets security |
| **Based in** | Lahore, Pakistan |

---

## Focus areas

| Area | What I am studying | Reference I follow |
|---|---|---|
| **Penetration testing** | Scoping, reconnaissance, testing, and reporting findings clearly | [PortSwigger Web Security Academy](https://portswigger.net/web-security) |
| **Web application security** | Injection, broken access control, authentication flaws, and how to fix them | [OWASP Top 10](https://owasp.org/www-project-top-ten/) |
| **Network security** | Protocols, traffic analysis, firewalls and segmentation | [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) |
| **Threat detection** | Attacker techniques, log analysis and incident response basics | [MITRE ATT&CK](https://attack.mitre.org/) |
| **Linux and scripting** | Command line, permissions, and automating small security tasks | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) |

## Learning roadmap

```mermaid
flowchart LR
    A[Foundations<br/>Linux, networking, Python] --> B[Web security<br/>OWASP Top 10 labs]
    B --> C[Detection<br/>logs, traffic, ATT&CK]
    C --> D[Applied project<br/>ML for intrusion detection]
```

## Planned labs

Each lab will get its own repository with the goal, setup, steps, findings and the fix.

- [ ] **Log analyzer:** flag repeated failed logins in server logs with Python
- [ ] **Web security write-ups:** one vulnerability per write-up, with cause, impact and prevention
- [ ] **Packet analysis notes:** normal traffic compared with suspicious traffic
- [ ] **Hardening checklist:** securing a fresh Linux server step by step

## Featured project

### [PakCar Price Predictor](https://github.com/f19uet192-ctrl/pakcar-price-predictor)

An end-to-end machine learning project that estimates used-car prices in Pakistan.

- **Data:** 7,835 listings collected with a Playwright scraper
- **Model:** XGBoost regression, R² 0.974 on held-out cars
- **Explainability:** SHAP shows which inputs raised or lowered each price
- **App:** [live on Streamlit](https://pakcar-price-predictor.streamlit.app)

*Built by [Hassam Javed](https://github.com/hassamjaved83-cell). This is my fork of the project.*

## How I work

- **Ethics first:** I only test systems I own or have written permission to test.
- **Document everything:** a finding is useful only if someone else can reproduce it.
- **Explain the fix:** every vulnerability write-up ends with how to prevent it.
- **Give credit:** work by others is always named and linked.

---

*Feedback on my work is welcome. Please open an issue on any repository.*

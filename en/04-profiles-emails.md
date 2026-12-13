# Module 04 — Profile & Email Investigation
## 🟡 Level: Intermediate

[← Module 03](03-web-reconnaissance.md) | [Next: Module 05 →](05-images-metadata-geolocation.md)

---

## Username Pivoting

People reuse the same alias across multiple services. Finding one account often leads to many others.

```
Alias "darkwolf99" on a forum → same nick on GitHub, Reddit, Steam → 
profile picture → reverse image search → real identity
```

### Sherlock: Search a Username Across 300+ Sites

```bash
git clone https://github.com/sherlock-project/sherlock.git
cd sherlock && pip install -r requirements.txt --break-system-packages

python3 sherlock.py username                     # Basic search
python3 sherlock.py username --print-found       # Only show found
python3 sherlock.py username --output result.txt # Save to file
python3 sherlock.py username --tor               # Via Tor
```

### WhatsMyName

- 🔗 [whatsmyname.app](https://whatsmyname.app) — Web interface
- 🔗 [github.com/webbreacher/whatsmyname](https://github.com/webbreacher/whatsmyname)

---

## Email Investigation

### epieos: The Universal Email Pivot

- 🔗 [epieos.com](https://epieos.com/)

**What you can find from an email:**
- Linked Google account (real name, profile picture)
- Associated phone number
- Google Calendar events
- Google Maps reviews
- Third-party service profiles

### hunter.io: Find Organisation Emails

- 🔗 [hunter.io](https://hunter.io)
- Finds all publicly known emails for a domain
- Reveals email format patterns (firstname.lastname@company.com)

### osint.industries

- 🔗 [osint.industries](https://osint.industries)
- Visual interface showing services linked to an email or phone

### UserSearch: Optional Hosted Research

- 🔗 [UserSearch](https://usersearch.com/)
- Username, email and phone research with premium data sources integrated in one platform.
- Some username checks need no account; full platform access requires an account and premium data is paid.
- Treat returned matches as leads and corroborate them against their original sources.

### HaveIBeenPwned: Data Breach Check

- 🔗 [haveibeenpwned.com](https://haveibeenpwned.com)
- Check if an email appeared in known data breaches

### gitrecon: Emails Exposed in GitHub

```bash
git clone https://github.com/GONZOsint/gitrecon.git
cd gitrecon && pip install -r requirements.txt --break-system-packages
python3 gitrecon.py -u github_username
```

---

## Email Investigation Workflow

```
email@gmail.com
    │
    ├── epieos.com ──────── Real name, Google photo, phone number
    ├── hunter.io ───────── Other emails from the same domain
    ├── haveibeenpwned ──── Data breaches containing this email
    ├── Sherlock ────────── Usernames matching the email prefix
    └── Google search ───── "email@gmail.com" → public mentions
```

---

> ⚠️ **Important:** These tools return **false positives**. Always verify with multiple sources before drawing conclusions.

---

[← Module 03](03-web-reconnaissance.md) | [Next: Module 05 — Images, Metadata & Geolocation →](05-images-metadata-geolocation.md)

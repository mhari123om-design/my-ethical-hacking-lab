# My Ethical Hacking Lab (Legal Practice Setup)

## Ye repo kyun banaya?
Maine ye repo isliye banaya taake main **ethical hacking / cybersecurity** ko **legal aur safe** tareeke se seekh sakoon.
Iska goal kisi ko harm karna ya unauthorized access lena nahi hai.
Iska goal hai:
- Security concepts samajhna
- Labs mein practice karna
- Interview/job ke liye skills build karna
- Real-world mein sirf **authorized** testing samajhna

## Is setup mein kya kya hai?

### 1) Linux Setup (Ubuntu on WSL2)
- Windows ke upar WSL2 use karke Ubuntu install kiya.
- Linux isliye use karte hain kyunki security tools aur practice environment Linux mein easily chalte hain.

### 2) Basic Tools Installed
- `python3` - scripting/automation ke liye
- `git` - code/version control ke liye
- `curl` - web requests test karne ke liye
- `nmap` - network/port scanning (authorized targets/labs par)
- `nc` (netcat) - network debugging/testing
- `tcpdump` - network traffic analysis
- `dig`, `whois` - DNS/domain info
- `sqlmap`, `nikto`, `whatweb`, `node/npm` - web security learning tools

### 3) Labs Folder
- `~/labs` - practice workspace
- `~/labs/notes/rules.txt` - rule: "Legal ethical hacking practice only"
- `~/labs/juice-shop` - OWASP Juice Shop (local vulnerable practice app)

## OWASP Juice Shop kya karta hai?
OWASP Juice Shop ek **intentionally vulnerable web application** hai.
Iska matlab: isme jaan-bujhkar security weaknesses rakhi gayi hain taake students/security learners safe environment mein practice kar saken.

Ye app sikhata hai:
- Web vulnerabilities kaise hoti hain
- Unka impact kya hota hai
- Unko kaise detect/fix kiya jata hai

**Important:** Ye sirf local/lab practice ke liye hai. Real websites/apps par bina permission test karna illegal hai.

## Legal Rule
Main sirf in cases mein testing/practice karunga:
- Apne local labs (jaise Juice Shop)
- TryHackMe / Hack The Box / PortSwigger Academy
- Bug bounty programs ke **scope** mein allowed targets
- Written permission/authorization wale systems

Bina permission kisi ka mobile, ERP, website, account ya server access karna illegal hai.

## Kaise chalayein (Juice Shop local lab)
```bash
cd ~/labs/juice-shop
source ~/.nvm/nvm.sh   # agar node nvm se install ho
npm start
```
Browser: http://localhost:3000

## Author
- GitHub: mhari123om-design
- Purpose: Legal cybersecurity learning / interview preparation

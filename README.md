# 🚀 Speedtest Automation with Ansible

Automated network speed testing using **Ookla Speedtest CLI** with retries, structured results, HTML reporting, and email notifications.

This project is production-ready and designed for scalability (tested with 1–15+ servers).

---

## 📁 Repository Structure

```
speedtest-auto/
├── speedtest-playbook.yaml        # Main Ansible playbook
├── inventory/                     # Inventory files
│   └── hosts
├── vars/
│   └── main.yml                   # Global variables (NO secrets)
├── vault/
│   └── secrets.yaml               # Encrypted secrets (ignored by git)
├── roles/
│   └── speedtest_role/
│       ├── tasks/
│       │   ├── install-speedtest.yml
│       │   ├── run-speedtest.yaml
│       │   ├── build-report.yaml
│       │   └── send-mail.yaml
│       ├── templates/
│       │   ├── report_email.html.j2
│       │   └── report_full.html.j2
│       └── vars/
│           └── main.yml
├── results/                       # Generated JSON results (gitignored)
├── reports/                       # Generated HTML reports (gitignored)
├── .gitignore
└── README.md
```

---

## ✅ Features

* 🔁 **Retry logic**: Each server tested up to 3 times
* ⏱️ **Smart delays**:
* 📊 **Professional HTML report** (table-based)
* 📧 **Email delivery** with SMTP
* 🔐 **Ansible Vault** for secrets
* 📈 Scales automatically with server count

---

## ⚙️ Requirements

* Ansible **2.14+**
* Python 3.9+
* Internet access
* Speedtest CLI (installed automatically)

Install required collection:

```bash
ansible-galaxy collection install community.general
```

---

## 🔐 Secrets Handling (Important)

Secrets are stored securely using **Ansible Vault**.

Create vault file:

```bash
ansible-vault create vault/secrets.yaml
```

Example content:

```yaml
vault_smtp_password: "YOUR_SMTP_PASSWORD"
```

> ⚠️ `vault/` is excluded from GitHub via `.gitignore`

---

## 🧪 Configure Speedtest Servers

Edit:

```
roles/speedtest_role/vars/main.yml
```

Example:

```yaml
speedtest_servers:
  - { id: 52806, name: "Kafr_El_Sheikh" }
  - { id: 51167, name: "Ismailia" }
  - { id: 27652, name: "Alexandria" }
```

➕ Add or remove servers freely — reports adjust automatically.

## ▶️ How to Run

From project root:

```bash
ansible-playbook speedtest-playbook.yaml --ask-vault-pass
```
---

## 📄 Output

* 📁 `results/` → Raw JSON speedtest results
* 📁 `reports/` → HTML reports
* 📧 Email sent automatically after execution

---

## ✉️ Email Report Details

* HTML table with:

  * Server name
  * Download / Upload speed
  * Ping
  * Status (success / fail)
* Signature included:

```
WE Automation
```

---

## 🧠 Notes

* Email is sent **even if one or more servers fail**
* Designed to avoid ISP blocking
* Safe for scheduled execution (cron)

---

## 🛠️ Troubleshooting

* YAML errors → Check indentation
* SMTP errors → Verify vault password
* Collection warning → Update Ansible or community.general

---

## 👨‍💻 Author

**Mohamed Omran**
Sr. Systems Engineer

---

## ⭐ Contribution

Pull requests and improvements are welcome.

---

> Built with stability, clarity, and zero drama 😄

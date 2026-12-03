## 2. Infrastructure Hardening

### 2.1 Definition

**Infrastructure Hardening** ဆိုသည်မှာ Server, Network, Operating System နှင့် Application များ၏ Security ကို မြှင့်တင်ရန် မလိုအပ်သော Services, Ports, Accounts နှင့် Configurations များကို ပိတ်ခြင်း၊ ဖယ်ရှားခြင်း သို့မဟုတ် ကန့်သတ်ခြင်း ဖြစ်သည်။

Hardening သည် Attack Surface ကို လျှော့ချရန် အရေးကြီးသည်။

### 2.2 Objectives

1. Unauthorized Access ကို ကာကွယ်ရန်။
2. Security Vulnerabilities များကို လျှော့ချရန်။
3. Attack Surface ကို လျှော့ချရန်။
4. Security Compliance ကို ထိန်းသိမ်းရန်။
5. System Configuration ကို Secure Baseline နှင့် ကိုက်ညီစေရန်။

### 2.3 Key Hardening Areas

| Area             | Security Measures                                 |
| ---------------- | ------------------------------------------------- |
| Operating System | Secure Configuration, Kernel Parameters           |
| User Accounts    | Least Privilege, MFA, Account Policies            |
| SSH              | Key-based Authentication, Root Login Restrictions |
| Network          | Firewall, Port Restrictions, Network Segmentation |
| Filesystem       | File Permissions, Ownership                       |
| Services         | Disable Unnecessary Services                      |
| Logging          | Audit Logging, Security Event Monitoring          |
| Encryption       | TLS, Data-at-Rest Encryption                      |

### 2.4 RHEL Hardening Example

အောက်ပါ Command များသည် RHEL Server တွင် အသုံးပြုနိုင်သော ဥပမာများ ဖြစ်သည်။

**Check SELinux Status**

```
getenforce
```

SELinux သည် `Enforcing` ဖြစ်နေပါက Security Policy များကို စတင်အသုံးချနေသည်။

**Check Firewall Status**

```
systemctl status firewalld
```

**Check Listening Ports**

```
ss -tulpn
```

**Check Failed Login Attempts**

```
lastb
```

**Apply Security Updates**

```
dnf update --security
```

### 2.5 Security Best Practices

- CIS Benchmarks ကို အသုံးပြုပါ။
- SELinux ကို Enforcing Mode တွင် ထားပါ။
- SSH Root Login ကို ကန့်သတ်ပါ။
- Unnecessary Services များကို ပိတ်ပါ။
- Firewall Rules များကို စနစ်တကျ သတ်မှတ်ပါ။
- Privileged Accounts များကို စောင့်ကြည့်ပါ။
- Security Baseline ကို ပုံမှန်စစ်ဆေးပါ။

**အရေးကြီးချက်:** Hardening လုပ်ဆောင်ရာတွင် Production Workload နှင့် Application Dependencies များကို စစ်ဆေးပါ။ Security Configuration တစ်ခုကြောင့် Application Service ပျက်သွားခြင်း မဖြစ်စေရန် ကြိုတင်စမ်းသပ်ပါ။

---

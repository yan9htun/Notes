## 3. Patch Management

### 3.1 Definition

**Patch Management** ဆိုသည်မှာ Operating System, Application နှင့် Firmware များတွင် ရှိနေသော Security Vulnerabilities, Software Bugs နှင့် Performance Issues များကို ပြုပြင်ရန် Updates များကို စနစ်တကျ စီမံခန့်ခွဲခြင်း ဖြစ်သည်။

Patch Management သည် Infrastructure Security နှင့် Stability အတွက် မရှိမဖြစ် လိုအပ်သည်။

### 3.2 Patch Categories

| Patch Type      | Purpose                                                |
| --------------- | ------------------------------------------------------ |
| Security Patch  | Security Vulnerabilities ကို ပြုပြင်ရန်                |
| Bug Fix         | Software Errors ကို ပြုပြင်ရန်                         |
| Feature Update  | Features အသစ်များ ထည့်သွင်းရန်                         |
| Kernel Update   | Kernel Issues နှင့် Vulnerabilities များကို ပြုပြင်ရန် |
| Firmware Update | Hardware Firmware ကို အဆင့်မြှင့်ရန်                   |

### 3.3 Patch Management Lifecycle

1. **Patch Identification**

   Available Patches နှင့် Security Advisories များကို ရှာဖွေပါ။
2. **Risk Assessment**

   Patch Priority, Severity နှင့် Business Impact ကို စစ်ဆေးပါ။
3. **Testing**

   Development သို့မဟုတ် Staging Environment တွင် စမ်းသပ်ပါ။
4. **Approval**

   Change Management Process အရ ခွင့်ပြုချက်ရယူပါ။
5. **Deployment**

   သတ်မှတ်ထားသော Maintenance Window အတွင်း Patch များကို Install လုပ်ပါ။
6. **Validation**

   Service, Application နှင့် System Health ကို စစ်ဆေးပါ။
7. **Documentation**

   Patch Records နှင့် Change History ကို မှတ်တမ်းတင်ပါ။

### 3.4 RHEL Patch Management Example

Check Available Updates:

```
dnf check-update
```

Install Security Updates:

```
dnf update --security
```

List Installed Kernel Versions:

```
rpm -q kernel
```

Check Current Kernel:

```
uname -r
```

Check Reboot Requirement:

```
needs-restarting -r
```

### 3.5 Best Practices

- Patch Management Policy တစ်ခု သတ်မှတ်ပါ။
- Critical Security Patches များကို ဦးစားပေးပါ။
- Production မတင်မီ Testing ပြုလုပ်ပါ။
- Backup သို့မဟုတ် Recovery Plan ကို ပြင်ဆင်ပါ။
- Maintenance Window ကို သတ်မှတ်ပါ။
- Patch Deployment ပြီးနောက် Validation ပြုလုပ်ပါ။
- Failed Patch များအတွက် Rollback Plan ထားရှိပါ။

---

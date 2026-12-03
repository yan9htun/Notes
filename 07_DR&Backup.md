## 7. Disaster Recovery & Backup

### 7.1 Definition

**Backup** ဆိုသည်မှာ Data နှင့် System Information များကို မူရင်းနေရာမှ သီးခြားနေရာတစ်ခုသို့ ကူးယူသိမ်းဆည်းခြင်း ဖြစ်သည်။

**Disaster Recovery (DR)** ဆိုသည်မှာ Disaster, Hardware Failure, Cyberattack သို့မဟုတ် Major Service Disruption ဖြစ်ပွားသောအခါ IT Services များကို ပြန်လည်အသုံးပြုနိုင်ရန် စီစဉ်ထားသော လုပ်ငန်းစဉ် ဖြစ်သည်။

Backup သည် Data ကို ပြန်လည်ရယူရန် ကူညီပေးသည်။

Disaster Recovery သည် Business Services များကို ပြန်လည်လည်ပတ်နိုင်ရန် ကူညီပေးသည်။

### 7.2 Backup Types

| Backup Type         | Description                                                          |
| ------------------- | -------------------------------------------------------------------- |
| Full Backup         | Data အားလုံးကို Backup ပြုလုပ်ခြင်း                                  |
| Incremental Backup  | နောက်ဆုံး Backup ပြီးနောက် ပြောင်းလဲသော Data ကိုသာ သိမ်းဆည်းခြင်း    |
| Differential Backup | နောက်ဆုံး Full Backup ပြီးနောက် ပြောင်းလဲသော Data ကို သိမ်းဆည်းခြင်း |
| Snapshot            | သတ်မှတ်ထားသောအချိန်၏ Data/System State ကို ဖမ်းယူခြင်း               |
| Replication         | Data ကို အခြား Storage သို့မဟုတ် Site သို့ ကူးပြောင်းထားခြင်း        |

### 7.3 RPO & RTO

DR Planning တွင် RPO နှင့် RTO သည် အလွန်အရေးကြီးသည်။

# RPO

**Recovery Point Objective**

Data Loss ကို လက်ခံနိုင်သော အများဆုံးအချိန်။

ဥပမာ – 15 minutes

# RTO

**Recovery Time Objective**

Service ကို ပြန်လည်အသုံးပြုနိုင်ရန် လက်ခံနိုင်သော အများဆုံးအချိန်။

ဥပမာ – 2 hours

**Practical Example**

Banking Application တစ်ခု၏ RPO ကို 15 minutes သတ်မှတ်ထားသည်။

RTO ကို 2 hours သတ်မှတ်ထားသည်။

ဆိုလိုသည်မှာ Disaster ဖြစ်ပွားပါက Data Loss သည် 15 minutes ထက် မကျော်လွန်စေရန် ရည်မှန်းထားပြီး Application Service ကို 2 hours အတွင်း ပြန်လည်အသုံးပြုနိုင်ရန် ရည်မှန်းထားခြင်း ဖြစ်သည်။

ဤတန်ဖိုးများသည် Business Requirements နှင့် Recovery Architecture အပေါ် မူတည်သည်။

### 7.4 Disaster Recovery Strategies

| Strategy         | Description                                                       |
| ---------------- | ----------------------------------------------------------------- |
| Backup & Restore | Backup မှ Data နှင့် Systems များကို ပြန်လည်တည်ဆောက်ခြင်း         |
| Pilot Light      | အခြေခံ Infrastructure ကို DR Site တွင် အသင့်ထားရှိခြင်း           |
| Warm Standby     | အချို့သော Services များကို အသင့် Run ထားခြင်း                     |
| Hot Standby      | Production နှင့် နီးစပ်သော အခြေအနေဖြင့် DR Site ကို အသင့်ထားခြင်း |
| Active-Active    | Site နှစ်ခုလုံးတွင် Workload များကို လည်ပတ်စေခြင်း                |

### 7.5 3-2-1 Backup Rule

# 3 – 2 – 1 Rule

# 3

**Copies**

Data Copies သုံးခု ထားရှိပါ။

# 2

**Media**

Storage Media မတူညီသော အမျိုးအစား နှစ်ခု အသုံးပြုပါ။

# 1

**Offsite**

Copy တစ်ခုကို Offsite တွင် ထားရှိပါ။

### 7.6 Enterprise Backup Technologies

- Commvault
- Dell NetWorker
- Veeam Backup & Replication
- Veritas NetBackup
- NetApp SnapMirror
- VMware Backup Solutions

### 7.7 Best Practices

- Backup Schedule ကို သတ်မှတ်ပါ။
- Backup Jobs များ၏ Status ကို စောင့်ကြည့်ပါ။
- Backup Data ကို Encrypt လုပ်ပါ။
- Immutable Backup သို့မဟုတ် Offline Backup ကို အသုံးပြုပါ။
- Backup Repository ကို Production Environment မှ ကာကွယ်ထားပါ။
- Restore Testing ကို ပုံမှန်ပြုလုပ်ပါ။
- DR Drills ကို အချိန်ဇယားအလိုက် ပြုလုပ်ပါ။
- RPO နှင့် RTO ကို Business Owners များနှင့် သဘောတူညီပါ။

**အရေးကြီးချက်:** Backup Job Successful ဖြစ်နေခြင်းသည် Data ကို ပြန်လည်ရယူနိုင်ကြောင်း အာမခံချက် မဟုတ်ပါ။ Restore Test အောင်မြင်မှသာ Recovery Capability ကို အတည်ပြုနိုင်သည်။

---

## 1. Infrastructure Rightsizing

### 1.1 Definition

**Rightsizing** ဆိုသည်မှာ Infrastructure Resources များကို အသုံးပြုနေသော Workload ၏ လိုအပ်ချက်နှင့် ကိုက်ညီအောင် ပြန်လည်ချိန်ညှိခြင်း ဖြစ်သည်။

Server တစ်လုံးတွင် CPU, RAM နှင့် Storage များကို လိုအပ်သည်ထက် ပိုမိုသတ်မှတ်ထားပါက Resource Waste ဖြစ်နိုင်သည်။

Resource မလုံလောက်ပါက Application Performance ကျဆင်းနိုင်သည်။

ထို့ကြောင့် Rightsizing သည် Resource Efficiency နှင့် Application Performance ကို ထိန်းညှိပေးသော လုပ်ငန်းစဉ်ဖြစ်သည်။

### 1.2 Objectives

Rightsizing ၏ အဓိကရည်ရွယ်ချက်များမှာ -

1. Resource Utilization ကို ပိုမိုကောင်းမွန်စေရန်။
2. Infrastructure Cost ကို လျှော့ချရန်။
3. Application Performance ကို ထိန်းသိမ်းရန်။
4. Overprovisioning ကို လျှော့ချရန်။
5. Underprovisioning ကို ကာကွယ်ရန်။

### 1.3 Key Components

| Resource        | စစ်ဆေးရမည့်အချက်                       |
| --------------- | -------------------------------------- |
| CPU             | Utilization, CPU Ready, Load Average   |
| Memory          | RAM Usage, Swap Usage, Memory Pressure |
| Storage         | Capacity, IOPS, Latency, Throughput    |
| Network         | Bandwidth, Packet Loss, Latency        |
| Virtual Machine | vCPU, vRAM, Disk Allocation            |

### 1.4 Implementation Process

**Step 1 – Collect Performance Data**

Server နှင့် Application များ၏ Performance Metrics များကို စုဆောင်းပါ။

**Step 2 – Analyze Workload**

CPU, Memory, Storage နှင့် Network Utilization ကို စစ်ဆေးပါ။

**Step 3 – Identify Resource Waste**

အသုံးပြုမှုနည်းသော VM များနှင့် Overallocated Resources များကို ရှာဖွေပါ။

**Step 4 – Adjust Resources**

Workload Requirements အပေါ် မူတည်ပြီး vCPU, RAM နှင့် Storage ကို ပြန်လည်သတ်မှတ်ပါ။

**Step 5 – Validate Performance**

ပြင်ဆင်ပြီးနောက် Application Performance ကို ပြန်လည်စစ်ဆေးပါ။

### 1.5 Practical Example

VM တစ်လုံးတွင် 8 vCPU နှင့် 32 GB RAM သတ်မှတ်ထားသည်။

သို့သော် 30 ရက်စာ Monitoring Data အရ CPU Utilization သည် ပျမ်းမျှ 15% ဖြစ်ပြီး Memory Utilization သည် 35% ဖြစ်နေသည်။

ထိုအခြေအနေတွင် Workload Peak Period နှင့် Business Requirements ကို ထည့်သွင်းစဉ်းစားပြီး Resource Allocation ကို ပြန်လည်သုံးသပ်နိုင်သည်။

**သတိပြုရန်:** Average Utilization တစ်ခုတည်းကို ကြည့်ပြီး Resource ကို ချက်ချင်းလျှော့ချခြင်း မပြုပါနှင့်။ Peak Workload နှင့် Business Criticality ကိုပါ စစ်ဆေးပါ။

---


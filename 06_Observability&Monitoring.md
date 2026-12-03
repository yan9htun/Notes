## 6. Observability & Monitoring

### 6.1 Definition

**Monitoring** ဆိုသည်မှာ Infrastructure နှင့် Application များ၏ Health, Availability နှင့် Performance ကို Metrics များမှတစ်ဆင့် စောင့်ကြည့်ခြင်း ဖြစ်သည်။

**Observability** ဆိုသည်မှာ System တစ်ခု၏ အတွင်းပိုင်းအခြေအနေကို ၎င်းမှ ထုတ်ပေးသော Telemetry Data များကို အသုံးပြုပြီး နားလည်သုံးသပ်နိုင်သော စွမ်းရည် ဖြစ်သည်။

Monitoring သည် ပြဿနာတစ်ခု ဖြစ်နေကြောင်း သိရှိစေသည်။

Observability သည် ပြဿနာ ဘာကြောင့်ဖြစ်နေသည်ကို ရှာဖွေရာတွင် ကူညီပေးသည်။

### 6.2 Three Pillars of Observability

**Metrics**

System Measurements

**Logs**

Event Records

**Traces**

Request Journey

**Metrics:** CPU, Memory, Disk, Network နှင့် Application Performance ကို တိုင်းတာသည်။

**Logs:** System Events, Application Errors နှင့် Security Events များကို မှတ်တမ်းတင်သည်။

**Traces:** Distributed Application တစ်ခုအတွင်း Request တစ်ခု၏ လမ်းကြောင်းကို လိုက်လံစစ်ဆေးသည်။

### 6.3 Common Monitoring Tools

| Tool          | Primary Purpose                     |
| ------------- | ----------------------------------- |
| Prometheus    | Metrics Collection                  |
| Grafana       | Visualization & Dashboards          |
| Alertmanager  | Alert Routing                       |
| ELK Stack     | Log Management & Analysis           |
| OpenTelemetry | Telemetry Instrumentation           |
| Zabbix        | Infrastructure Monitoring           |
| PRTG          | Network & Infrastructure Monitoring |

### 6.4 Important Monitoring Metrics

| Category     | Metrics                            |
| ------------ | ---------------------------------- |
| CPU          | Utilization, Load Average          |
| Memory       | Used Memory, Swap, Memory Pressure |
| Disk         | Capacity, IOPS, Latency            |
| Network      | Bandwidth, Packet Loss             |
| Application  | Response Time, Error Rate          |
| Availability | Uptime, Service Status             |

### 6.5 Four Golden Signals

Distributed Systems နှင့် Application Monitoring တွင် အောက်ပါ Golden Signals လေးခုသည် အရေးကြီးသည်။

1. **Latency** – Request တစ်ခုကို ပြန်လည်ဖြေကြားရန် ကြာမြင့်သောအချိန်။
2. **Traffic** – System မှတစ်ဆင့် ဖြတ်သန်းနေသော Request ပမာဏ။
3. **Errors** – Failed Requests နှင့် Error Rate။
4. **Saturation** – System Resources များ၏ အသုံးပြုမှုအဆင့်နှင့် Capacity Pressure။

### 6.6 Best Practices

- Critical Infrastructure များအတွက် Monitoring ထားရှိပါ။
- Alert Threshold များကို သတ်မှတ်ပါ။
- False Alerts များကို လျှော့ချပါ။
- Centralized Logging ကို အသုံးပြုပါ။
- Monitoring Data ကို Retention Policy အတိုင်း သိမ်းဆည်းပါ။
- Service-Level Indicators (SLIs) နှင့် Service-Level Objectives (SLOs) များ သတ်မှတ်ပါ။
- Alert ဖြစ်လာပါက Incident Response Process အတိုင်း ဆောင်ရွက်ပါ။

---

## 4. Containerization

### 4.1 Definition

**Containerization** ဆိုသည်မှာ Application နှင့် ၎င်းအတွက် လိုအပ်သော Libraries, Dependencies နှင့် Configuration များကို Container Image တစ်ခုအတွင်း ထည့်သွင်းပြီး သီးခြား Environment အဖြစ် Run နိုင်စေရန် ပြုလုပ်ခြင်း ဖြစ်သည်။

Container များသည် Host Operating System ၏ Kernel ကို မျှဝေအသုံးပြုသည်။

ထို့ကြောင့် Virtual Machine များထက် ပိုမိုပေါ့ပါးပြီး Startup Time ပိုမိုမြန်ဆန်နိုင်သည်။

### 4.2 Container vs Virtual Machine

**Virtual Machine**

- Guest OS ပါဝင်သည်။
- Hypervisor ပေါ်တွင် Run သည်။
- Resource Overhead ပိုများနိုင်သည်။

**Container**

- Host Kernel ကို မျှဝေသည်။
- Container Runtime ပေါ်တွင် Run သည်။
- Lightweight ဖြစ်သည်။

### 4.3 Core Components

| Component          | Description                                      |
| ------------------ | ------------------------------------------------ |
| Container Image    | Application နှင့် Dependencies ပါဝင်သော Template |
| Container Runtime  | Container များကို Run စေသော Software             |
| Docker / Podman    | Container Management Tools                       |
| Container Registry | Container Images များ သိမ်းဆည်းရာနေရာ            |
| Kubernetes         | Container Orchestration Platform                 |
| Persistent Volume  | Container Data များကို ဆက်လက်သိမ်းဆည်းရန်        |

### 4.4 Basic Docker Commands

Download Image:

```
docker pull nginx
```

Run Container:

```
docker run -d -p 8080:80 nginx
```

List Containers:

```
docker ps
```

View Logs:

```
docker logs <container_id>
```

Stop Container:

```
docker stop <container_id>
```

### 4.5 Containerization Best Practices

- Trusted Base Images များကို အသုံးပြုပါ။
- Container Images များကို Scan လုပ်ပါ။
- Containers များကို Root User အဖြစ် မလိုအပ်ဘဲ မ Run ပါနှင့်။
- Secrets များကို Image အတွင်း မထည့်ပါနှင့်။
- Resource Limits သတ်မှတ်ပါ။
- Persistent Data အတွက် Volumes အသုံးပြုပါ။
- Kubernetes တွင် Readiness နှင့် Liveness Probes သတ်မှတ်ပါ။
- Container Image Versions များကို ထိန်းချုပ်ပါ။

---

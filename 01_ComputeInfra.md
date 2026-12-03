# Compute Infrastructure (ကွန်ပျူတာအခြေခံ Infrastructure)

Compute Infrastructure ဆိုသည်မှာ IT Systems တစ်ခုအတွင်း Application များ၊ Operating Systems များ၊ Database များ၊ Virtual Machines များနှင့် Workloads များကို Run လုပ်ဆောင်ပေးသည့် Hardware Resources များနှင့် Computing Environment များကို ဆိုလိုသည်။

Data Center တစ်ခုတွင် Compute Infrastructure သည် အဓိကအရေးပါသော Infrastructure Layer တစ်ခုဖြစ်သည်။

Compute Infrastructure တွင် အဓိကပါဝင်သည့် Components များမှာ -

1. Physical Servers
2. CPU (Central Processing Unit)
3. RAM (Random Access Memory)
4. GPU (Graphics Processing Unit)
5. Blade Servers
6. Rack Servers

## 1. Physical Servers

Gigabyte R283-S90 | Intel Xeon Rack Server 6NR283S90DR000AAE2

2023世代伺服器平臺大更新掀開序幕：HPE第11代伺服器產品登場 | iThome

Intel Xeon 6980P vs. AMD EPYC 9755 128-Core Showdown With The Latest Linux Software For EOY2025 Review - Phoronix

Physical Server ဆိုသည်မှာ Operating System နှင့် Application များကို တိုက်ရိုက် Run လုပ်နိုင်ရန် တည်ဆောက်ထားသော Physical Hardware Computer တစ်လုံးဖြစ်သည်။

Desktop Computer နှင့် ဆင်တူသော်လည်း Server များသည် 24/7 Operation, High Availability, Reliability နှင့် Scalability တို့အတွက် Design လုပ်ထားခြင်းဖြစ်သည်။

Physical Server ၏ အဓိက Components များ

- CPU – Processing လုပ်ဆောင်ရန်
- RAM – Temporary Memory အဖြစ် အသုံးပြုရန်
- Storage (HDD/SSD/NVMe) – Data များသိမ်းဆည်းရန်
- NIC (Network Interface Card) – Network ချိတ်ဆက်ရန်
- RAID Controller – Storage Redundancy နှင့် Management အတွက်
- PSU (Power Supply Unit) – Power ပေးရန်
- Cooling Fans – Temperature ထိန်းချုပ်ရန်
- Motherboard – Hardware Components များကို ချိတ်ဆက်ရန်

Physical Server ကို အသုံးပြုသည့်နေရာများ

- Web Server
- Database Server
- Application Server
- File Server
- Virtualization Server
- Backup Server
- Domain Controller

IT Systems Engineer အနေဖြင့် သိထားသင့်သည့်အချက်

Physical Server တစ်လုံးတွင် Hypervisor (VMware ESXi, Microsoft Hyper-V, Proxmox VE) တင်ပြီး Virtual Machines (VMs) အများအပြား Run နိုင်သည်။

## 2. CPU (Central Processing Unit)

AMD EPYC Rome Supercomputer To Feature 200,000 Processing Cores

[wccftech.com](<https://wccftech.com/amd-epyc-rome-atos-bullsequana-xh2000-supercomputer-200000-cores/?utm_source=chatgpt.com>)

CPU ဆိုသည်မှာ Server ၏ Processing Brain ဖြစ်သည်။

Server ပေါ်တွင် Run နေသော Operating System, Application, Database နှင့် Virtual Machines များ၏ Instructions များကို Process လုပ်ပေးသည်။

CPU ၏ အဓိက Specifications များ

| Terminology | ရှင်းလင်းချက် |
| --- | --- |
| Socket | CPU တပ်ဆင်နိုင်သည့် Motherboard Connection |
| Core | Independent Processing Unit |
| Thread | CPU Processing Task များကို Handle လုပ်သည့် Logical Execution Path |
| Clock Speed | CPU လုပ်ဆောင်နှုန်း (GHz) |
| Cache | CPU အတွင်းရှိ High-Speed Memory |
| TDP | CPU ၏ Thermal Design Power |
| NUMA | Multi-Processor Memory Architecture |

Server CPU Examples

- Intel Xeon Scalable
- AMD EPYC

ဥပမာ

Server တစ်လုံးတွင် -

- 2 × Intel Xeon CPUs
- CPU တစ်လုံးလျှင် 24 Cores

ဆိုပါက -

Total Physical CPU Cores = 2 × 24 = 48 Cores

Hyper-Threading သို့မဟုတ် SMT ကို Support လုပ်ပါက Logical CPU Threads သည် 96 ဖြစ်နိုင်သည်။

IT Systems Engineer အနေဖြင့် CPU ကို ဘယ်လိုစဉ်းစားမလဲ။

- VM အများအပြား Run မည်ဆိုပါက CPU Core များကို စဉ်းစားရမည်။
- Database Workload များအတွက် CPU Performance အရေးကြီးသည်။
- CPU Utilization မြင့်နေပါက Application Performance ကျဆင်းနိုင်သည်။
- CPU Overcommitment ကို Virtualization Environment တွင် သတိထားရမည်။

## 3. RAM (Random Access Memory)

ASUS RS700-E12-RS12U-2KW10G 1U Rackmount Server | Dual Intel Xeon 6 Scalable | 32x DDR5 ECC | 12x Hot-Swap NVMe Tri-Mode | Dual 10GbE | PCIe 5.0 | 2000W Redundant Titanium PSU - Newegg.com

[newegg.com](<https://www.newegg.com/asus-rs700-e12-rs12u-2kw10g/p/N82E16816110230?utm_source=chatgpt.com>)

RAM သည် Server အတွင်း လက်ရှိ Run နေသော Operating System, Application နှင့် Process များအတွက် Temporary Working Memory အဖြစ် အသုံးပြုသည်။

CPU က Data များကို အလျင်အမြန် Access လုပ်နိုင်ရန် RAM ကို အသုံးပြုသည်။

RAM သည် Volatile Memory ဖြစ်သောကြောင့် Power ပိတ်လိုက်ပါက RAM အတွင်းရှိ Data များ ပျောက်ဆုံးသွားသည်။

Server RAM အမျိုးအစားများ

- ECC RAM (Error-Correcting Code)
- RDIMM (Registered DIMM)
- LRDIMM (Load-Reduced DIMM)
- DDR4
- DDR5

ECC RAM ဆိုတာဘာလဲ။

ECC (Error-Correcting Code) သည် Memory Error အချို့ကို Detect လုပ်ပြီး Correct လုပ်ပေးနိုင်သည့် Technology ဖြစ်သည်။

Enterprise Server များတွင် Data Integrity နှင့် System Stability အတွက် အရေးကြီးသည်။

RAM Capacity ဥပမာ

| Component | Capacity |
| --- | --- |
| RAM Slot 1 | 32 GB |
| RAM Slot 2 | 32 GB |
| RAM Slot 3 | 32 GB |
| RAM Slot 4 | 32 GB |
| Total RAM | 128 GB |

IT Systems Engineer အနေဖြင့် RAM ကို ဘယ်လိုစဉ်းစားမလဲ။

- VM တစ်ခုချင်းစီအတွက် RAM Allocation သတ်မှတ်ရမည်။
- Database Server များတွင် RAM Capacity အရေးကြီးသည်။
- RAM မလုံလောက်ပါက Memory Pressure နှင့် Swapping ဖြစ်နိုင်သည်။
- Memory Channel နှင့် NUMA Configuration ကိုလည်း ထည့်သွင်းစဉ်းစားရမည်။

## 4. GPU (Graphics Processing Unit)

NVIDIA H100 | NVIDIA データセンターGPUシリーズ | 株式会社アスク

[ask-corp.jp](<https://www.ask-corp.jp/products/nvidia/nvidia-tesla/nvidia-h100.html?utm_source=chatgpt.com>)

GPU သည် Parallel Processing အတွက် အထူးပြုထားသော Processor ဖြစ်သည်။

CPU သည် General-purpose Processing အတွက် အသုံးပြုသော်လည်း GPU သည် Parallel Computation အများအပြားကို တစ်ပြိုင်နက်လုပ်ဆောင်ရန် သင့်တော်သည်။

GPU ကို အသုံးပြုသည့် Workloads များ

- Artificial Intelligence (AI)
- Machine Learning (ML)
- Deep Learning
- Large Language Models (LLM)
- Scientific Computing
- 3D Rendering
- Video Processing

GPU Examples

- NVIDIA H100
- NVIDIA H200
- NVIDIA A100
- NVIDIA L40S

CPU နှင့် GPU ကွာခြားချက်

| CPU | GPU |
| --- | --- |
| General-purpose Processing | Parallel Processing |
| Core အရေအတွက်နည်းပြီး Powerful Cores | Processing Cores များပြား |
| OS နှင့် Applications များ Run | AI/ML နှင့် Compute-intensive Workloads |
| System Control နှင့် Logic | Large-scale Mathematical Computation |

IT Systems Engineer အနေဖြင့် GPU Infrastructure တွင် သိထားရမည့်အချက်များ

- GPU Memory (VRAM)
- PCIe Gen4 / Gen5
- GPU Power Consumption
- GPU Cooling
- GPU Driver
- CUDA
- GPU Passthrough
- NVIDIA vGPU

GPU Server တည်ဆောက်ရာတွင် Power နှင့် Cooling Requirements များကို သေချာတွက်ချက်ရန် လိုအပ်သည်။

## 5. Blade Servers

Supermicro SuperBlade Enclosure SBE-614E-822

HPE Synergy 12000 Frame with 1x Frame Link Module 2x Power Supplies 10x Fans - Office Depot

Châssis Dell PowerEdge MX7000 | www.celeris.fr

Blade Server ဆိုသည်မှာ Server တစ်လုံးချင်းစီကို Thin Modular Form Factor အဖြစ် တည်ဆောက်ထားပြီး Blade Chassis တစ်ခုအတွင်း ထည့်သွင်းအသုံးပြုသည့် Server Architecture ဖြစ်သည်။

Blade Server တစ်ခုချင်းစီကို Blade ဟုခေါ်သည်။

Blade Chassis တစ်ခုတွင် Blade Server အများအပြား ထည့်သွင်းနိုင်သည်။

Blade Server Architecture

အဓိက Components များမှာ -

1. Blade Chassis – Blade များ ထည့်သွင်းထားသည့် Enclosure
2. Compute Blades – Individual Server Modules
3. Management Module – Centralized Management
4. Network Interconnect – Network Connectivity
5. Shared Power Supply – Power Distribution
6. Cooling Fans – Cooling Management

Blade Server ၏ အားသာချက်များ

- High-Density Computing
- Centralized Management
- Shared Power and Cooling
- Less Physical Cable Clutter
- Easier Hardware Expansion

အားနည်းချက်များ

- Initial Cost မြင့်နိုင်သည်။
- Chassis ပေါ်တွင် Dependency ရှိသည်။
- Vendor-specific Hardware Ecosystem ဖြစ်နိုင်သည်။
- Chassis တစ်ခုလုံး၏ Power နှင့် Cooling Planning လိုအပ်သည်။

အသုံးပြုသည့်နေရာများ

- Enterprise Data Centers
- Private Cloud Infrastructure
- Virtualization Clusters
- High-Density Computing Environments

## 6. Rack Servers

DELL EMC POWEREDGE R960

HPE ProLiant DL380 G10 2U Rack Server - 1 Xeon Silver 4210R 2.40 GHz - 32 GB RAM - Serial ATA/600, 12Gb/s SAS Controller - Caretek IT Solutions

Cosa significa Rack - Wikibit

Rack Server ဆိုသည်မှာ Standard Server Rack အတွင်း တပ်ဆင်နိုင်ရန် Design လုပ်ထားသော Server ဖြစ်သည်။

Rack Server များကို Rack Unit (U) ဖြင့် တိုင်းတာသည်။

Rack Unit (U) ဆိုတာဘာလဲ။

1U = 1.75 inches (44.45 mm)

| Rack Size | Height |
| --- | --- |
| 1U | 1.75 inches |
| 2U | 3.5 inches |
| 4U | 7 inches |
| 8U | 14 inches |

Rack Server Examples

- Dell PowerEdge R650
- Dell PowerEdge R750
- HPE ProLiant DL360
- HPE ProLiant DL380
- Lenovo ThinkSystem SR650

Rack Server Architecture

- Server Chassis
- CPU
- RAM
- Storage
- Network Interface Cards
- Power Supply
- Cooling Fans
- Rack Rails

Rack Server ၏ အားသာချက်များ

- Standardized Rack Installation
- Flexible Hardware Configuration
- Easier Server Replacement
- Independent Server Management
- Suitable for Small to Large Data Centers

Rack Server ကို အသုံးပြုသည့်နေရာများ

- Enterprise IT Infrastructure
- Web Hosting
- Virtualization
- Database Infrastructure
- Cloud Computing
- Backup and Storage Infrastructure

## 7. Blade Server vs Rack Server

Blade Server vs Rack Server: Key Differences & When to Choose Each

Basic Components of a Data Center: A Comprehensive Overview

Blog-Beitrag: Was ist ein Rack Server?

| Comparison | Blade Server | Rack Server |
| --- | --- | --- |
| Form Factor | Modular Blade | Rack-mounted |
| Installation | Blade Chassis | Server Rack |
| Power | Often Shared | Usually Individual PSU |
| Cooling | Chassis-based | Server-based |
| Management | Centralized Chassis Management | Individual / Centralized |
| Density | Very High | Depends on 1U/2U/4U |
| Expansion | Chassis-based | Rack-based |
| Cost | Chassis Investment လိုအပ် | Flexible Initial Investment |
| Usage | Large Enterprise | Small to Large Enterprise |

ဘယ်အချိန်မှာ ဘာကိုရွေးချယ်မလဲ။

- Rack Server – Flexible Configuration, Independent Server Deployment နှင့် General-purpose Infrastructure အတွက် သင့်တော်သည်။
- Blade Server – High-Density Computing နှင့် Centralized Hardware Management လိုအပ်သည့် Enterprise Data Center များအတွက် သင့်တော်သည်။

## 8. Compute Infrastructure – Overall Architecture

အောက်ပါပုံစံသည် Data Center တစ်ခုတွင် Compute Infrastructure မည်သို့တည်ဆောက်ထားသည်ကို ရှင်းပြထားခြင်းဖြစ်သည်။

Evolution Of Data Centers | BPI - The destination for everything process related -

[businessprocessincubator.com](<https://www.businessprocessincubator.com/content/evolution-of-data-centers/?utm_source=chatgpt.com>)

Infrastructure Architecture Flow

text

```text
        DATA CENTER
             |
      Physical Servers
             |
    +--------+--------+
    |        |        |
   CPU      RAM      GPU
    |        |        |
    +--------+--------+
             |
       Hypervisor
    (VMware / Hyper-V)
             |
      Virtual Machines
             |
    +--------+--------+
    |        |        |
   Web    Database  Application
  Server    Server    Server
```

Physical Infrastructure ပေါ်တွင် Hypervisor တင်ပြီး Virtual Machines များကို Create လုပ်ကာ Workloads များကို ခွဲဝေ Run နိုင်သည်။

## 9. Practical Example – Enterprise Compute Infrastructure

ဥပမာအားဖြင့် Enterprise Data Center တစ်ခုအတွက် Compute Infrastructure တည်ဆောက်မည်ဆိုပါစို့။

| Hardware | Configuration |
| --- | --- |
| Server Type | Rack Server |
| Server Quantity | 3 |
| CPU | 2 × 24-Core CPU per Server |
| RAM | 512 GB per Server |
| Storage | SSD / NVMe |
| Network | Dual 10GbE / 25GbE |
| Power | Redundant PSU |
| Hypervisor | VMware ESXi |
| Management | vCenter |

Total Compute Resources

- Physical Servers = 3
- Total CPU Cores = 144 Cores
- Total RAM = 1.5 TB
- Hypervisor = VMware ESXi
- Management Platform = vCenter

ဒီ Infrastructure ပေါ်တွင် VM များစွာ Create လုပ်ပြီး Web Server, Database Server, Application Server နှင့် Domain Controller များကို Run နိုင်သည်။

## 10. IT Systems Engineer အတွက် အဓိက မှတ်သားရမည့် Terminologies

| Terminology | အဓိပ္ပာယ် |
| --- | --- |
| Compute | Processing Resources |
| Physical Server | Hardware Server |
| CPU | Processing Unit |
| Core | Physical Processing Unit |
| Thread | Logical Execution Unit |
| RAM | Temporary Working Memory |
| ECC | Error-Correcting Code |
| GPU | Parallel Processing Unit |
| VRAM | GPU Memory |
| RAID | Redundant Array of Independent Disks |
| NIC | Network Interface Card |
| PSU | Power Supply Unit |
| Hypervisor | Virtualization Platform |
| VM | Virtual Machine |
| Blade Server | Modular Server |
| Rack Server | Rack-mounted Server |
| NUMA | Non-Uniform Memory Access |
| High Availability | Service Availability ကို မြင့်မားစေသည့် Design |
| Redundancy | Backup Components ထားရှိခြင်း |
| Scalability | Infrastructure တိုးချဲ့နိုင်စွမ်း |
| Capacity Planning | Resource လိုအပ်ချက် ကြိုတင်တွက်ချက်ခြင်း |

## 11. Systems Engineer တစ်ယောက်အနေဖြင့် လက်တွေ့လေ့လာသင့်သည့်အရာများ

အောက်ပါအချက်များကို လက်တွေ့သိရှိထားပါက Enterprise Compute Infrastructure ကို ပိုမိုနားလည်လာနိုင်သည်။

- [ ]Physical Server Hardware Installation
- [ ]CPU and RAM Configuration
- [ ]RAID Configuration
- [ ]BIOS / UEFI Configuration
- [ ]iDRAC (Dell) / iLO (HPE) Management
- [ ]Firmware Upgrade
- [ ]Hypervisor Installation
- [ ]Virtual Machine Deployment
- [ ]CPU and Memory Monitoring
- [ ]Server Hardware Health Monitoring
- [ ]Server Power and Cooling Management
- [ ]High Availability and Failover Configuration

အရေးကြီးဆုံး မှတ်သားရန်

Compute Infrastructure ဆိုတာ Server တစ်လုံးတည်းကို ဆိုလိုခြင်းမဟုတ်ပါ။ CPU, RAM, GPU, Storage, Network Connectivity, Power, Cooling နှင့် Virtualization တို့ ပေါင်းစပ်ထားသော Enterprise Computing Foundation တစ်ခုဖြစ်သည်။

ဒီ Foundation ကို ကောင်းမွန်စွာ Design လုပ်နိုင်မှသာ Enterprise Application များ၊ Private Cloud နှင့် Data Center Services များကို Stable, Reliable, Scalable ဖြစ်အောင် တည်ဆောက်နိုင်မည်ဖြစ်သည်။

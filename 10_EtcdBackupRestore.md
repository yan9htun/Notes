# etcd Snapshot Backup & Restore Guide (Kubernetes)

> etcd snapshot ကို restore လုပ်နိုင်မှ backup ဖြစ်တယ်။ Snapshot file တစ်ခုတည်းနဲ့ မလုံလောက်ဘူး — encryption key, certificate တွေနဲ့ restore rehearsal ပါ လိုတယ်။

## 1. ဘာကြောင့် အရေးကြီးလဲ

Kubernetes cluster ရဲ့ state အားလုံး (Deployment, Service, Secret, ConfigMap, RBAC…) က etcd ထဲမှာ ရှိတယ်။ etcd ပျက်ရင် cluster ကို အစက ပြန်ဆောက်ရမယ်။ Snapshot က အဲဒီ state ရဲ့ point-in-time copy ပါ။

Encryption at rest သုံးထားရင် Secret တွေက snapshot ထဲမှာ encrypted bytes အဖြစ်ပဲ ပါတယ်။ အဲဒီအချိန်က encryption key မရှိရင် restored API server က Secret တွေကို ဖတ်မရဘူး — snapshot ရှိပေမယ့် backup မဖြစ်တဲ့ အခြေအနေပါ။

## 2. Backup မှာ ပါရမယ့် အရာတွေ

| အရာ | ဘာကြောင့် |
|---|---|
| etcd snapshot (`snapshot.db`) | Cluster state |
| Encryption configuration + key | Secret တွေ decrypt လုပ်ဖို့ |
| etcd CA + server/peer certificates | etcd member တွေ အချင်းချင်း trust လုပ်ဖို့ |
| kube-apiserver certificates | API server ပြန်တက်ဖို့ |
| Static pod manifests (`/etc/kubernetes/manifests/`) | Control plane component တွေ ပြန်ဆောက်ဖို့ |
| kubeadm config / cluster config | Version, CIDR, feature gate တွေ တူအောင် |

ဒါတွေကို control plane အပြင်မှာ (object storage / backup server) သိမ်းပါ။ Snapshot နဲ့ key ကို နေရာတစ်ခုတည်းမှာ မထားပါနဲ့ — key ပျောက်ရင် snapshot က အသုံးမဝင်သလို၊ နှစ်ခုလုံး တစ်ပြိုင်နက် ပေါက်ရင် Secret အားလုံး ပေါက်တယ်။

## 3. Snapshot ယူနည်း (kubeadm cluster)

```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot-$(date +%F-%H%M).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Verify လုပ်ပါ:

```bash
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot-YYYY-MM-DD-HHMM.db --write-out=table
```

Hash, revision, total keys ပေါ်ရမယ်။ Status မထွက်ရင် snapshot ကို မယုံပါနဲ့။

Encryption config ကိုလည်း တစ်ခါတည်း copy ယူထားပါ (ဥပမာ `/etc/kubernetes/encryption-config.yaml` — path က cluster အလိုက် ကွဲနိုင်တယ်)။

## 4. Restore လုပ်နည်း (single control plane)

1. API server နဲ့ etcd static pod ကို ရပ်ပါ — manifest တွေကို ခဏ ရွှေ့ထားပါ:
   ```bash
   mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
   mv /etc/kubernetes/manifests/etcd.yaml /tmp/
   ```
2. Snapshot ကို data directory အသစ်ထဲ restore လုပ်ပါ:
   ```bash
   ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
     --data-dir=/var/lib/etcd-restored
   ```
3. etcd manifest ထဲက data-dir volume ကို `/var/lib/etcd-restored` ဘက် ညွှန်ပါ (ဒါမှမဟုတ် restored directory ကို မူလနေရာ ပြန်ရွှေ့ပါ — မူလ data ကို အရင် backup ယူထားပါ)။
4. Encryption config/key က snapshot အချိန်က version အတိုင်း ရှိမရှိ စစ်ပါ။
5. Manifest တွေ ပြန်ထားပြီး kubelet က static pod တွေ ပြန်တင်တာ စောင့်ပါ။
6. Verify: `kubectl get nodes`, `kubectl get pods -A`, Secret တစ်ခု ဖတ်ကြည့်ပါ။

HA control plane (etcd member ၃ ခု) ဆိုရင် member တိုင်းကို တူညီတဲ့ snapshot ကနေ restore လုပ်ပြီး initial-cluster membership ကို ပြန်သတ်မှတ်ရတယ် — Kubernetes official docs ရဲ့ etcd restore procedure ကို လိုက်ပါ။

## 5. Restore rehearsal

Backup ကို တစ်ခါမှ restore မစမ်းဖူးရင် backup ရှိတယ်လို့ မပြောနိုင်ဘူး။

- သုံးလတစ်ခါ (အနည်းဆုံး) test cluster / VM မှာ snapshot ကနေ restore လုပ်ကြည့်ပါ။
- Secret ဖတ်ရမရ၊ node Ready ဖြစ်မဖြစ်၊ workload တက်မတက် စစ်ပါ။
- Restore ကြာချိန် (RTO) ကို မှတ်ထားပါ — DR plan မှာ အဲဒီကိန်းဂဏန်း လိုတယ်။

## 6. Common mistakes

- Snapshot ပဲ သိမ်းပြီး encryption key မသိမ်းတာ — Secret တွေ ပြန်မရဘူး။
- Snapshot ကို control plane node ပေါ်မှာပဲ ထားတာ — node ပျက်ရင် snapshot ပါ ပျက်တယ်။
- Key rotate လုပ်ပြီးနောက် snapshot အဟောင်းတွေအတွက် key အဟောင်း မသိမ်းတာ။
- `snapshot status` မစစ်ဘဲ cron job အောင်တယ်လို့ ထင်တာ။
- Restore rehearsal တစ်ခါမှ မလုပ်ဖူးတာ။

## References

- Kubernetes docs: Operating etcd clusters for Kubernetes — https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/
- etcd docs: Disaster recovery — https://etcd.io/docs/latest/op-guide/recovery/
- Kubernetes docs: Encrypting Secret Data at Rest — https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/

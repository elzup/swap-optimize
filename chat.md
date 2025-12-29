---

## 結論整理

| 環境                    | swapサイズ差 / swappiness 検証 |
| --------------------- | ------------------------ |
| macOS 直               | ❌ 不可                     |
| Docker for Mac        | ❌ 不可                     |
| **Linux VM + Docker** | ✅ **可能**                 |
| Linux 実機              | ✅ 可能                     |

理由：
Docker for Mac は **Linux VM の中で Docker が動いており**、
macOS 側の swap / メモリ管理を制御できないためです。

---

## ✅ 最小構成（おすすめ）

**mac + Linux VM（Ubuntu） + Docker**

- VM：UTM / Parallels / VMware / VirtualBox（どれでも可）
- VM メモリ：4〜8GB
- VM 内で swap 2G / 4G を切り替えて計測

---

## 検証手順（最小）

### ① Linux VM 内で swap 設定

```bash
# 例：2G
sudo swapoff -a
sudo rm -f /swapfile
SWAPSIZE=2G
sudo fallocate -l $SWAPSIZE /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo sysctl vm.swappiness=10
```

---

### ② Docker コンテナ起動（メモリ制限付き）

```bash
docker run --rm -it \
  --memory=3g \
  --memory-swap=3g \
  python:3.11 bash
```

※ `--memory-swap` を `--memory` と同値にすると
**コンテナ内 swap なし・ホスト swap のみ使用**になります。

---

### ③ メモリを踏ませる（コンテナ内）

```bash
python3 - <<'EOF'
a = bytearray(2500 * 1024 * 1024)
input("allocated")
EOF
```

---

### ④ 計測対象

```bash
time python3 - <<'EOF'
s = 0
for i in range(40_000_000):
    s += i
print(s)
EOF
```

---

### ⑤ 観測（VM 側）

```bash
free -h
vmstat 1
```

記録：

- `time` の real
- `si / so`（swap in / out）

---

## 比較方法

- swap 2G / 4G で ①〜⑤ を同条件で実施
- real 時間と swap I/O を比較

---

## 重要な注意

- **Docker だけでは swap サイズ差は作れない**
- 差が出るのは
  **「ホスト Linux の swap 戦略」**
- Docker は「踏ませ役」と割り切る

---

### まとめ

> **Docker は検証の舞台装置、主役は Linux の swap**

この構成なら、
**2G の方が速くなるケース**も再現できます。

必要でしたら

- Jetson 実機向け最短手順
- zram 併用比較
  も出します。

---

## GitHub Actions による検証結果 (2025-12-29)

### 検証環境

- **Runner**: ubuntu-latest (RAM 15GB)
- **メモリ制限**: systemd-run で cgroup MemoryMax=3G
- **swappiness**: 60
- **確保メモリ**: 2.8GB (2800MB)

### 検証条件

| パラメータ | 値 |
|-----------|-----|
| swap サイズ | 1G / 2G / 4G |
| cgroup メモリ上限 | 3GB |
| 確保メモリ | 2.8GB |
| ベンチマーク | 40M回ループ + 1M回ランダムアクセス |

### 結果

| Swap サイズ | ALLOC_TIME | BENCH_TIME | RAND_TIME |
|-------------|------------|------------|-----------|
| 1G | 0.38s | **3.41s** | 0.82s |
| 2G | 0.71s | 3.01s | 0.75s |
| 4G | 0.37s | **2.97s** | 0.76s |

### 考察

1. **BENCH_TIME の差**: 1G (3.41s) vs 4G (2.97s) で約 **15% の差**
2. **swap 使用量**: 実際の swap 使用は 0B（RAM が十分にあるため swap out は発生せず）
3. **差の原因**: runner の負荷ばらつき、または cgroup によるメモリ圧力の影響と推測

### 課題

- GitHub Actions runner は RAM 15GB と潤沢なため、**swap を強制的に使わせることが困難**
- より厳しい条件（低メモリ環境）での検証には Linux VM が必要

### ワークフロー

https://github.com/elzup/swap-optimize/actions

```yaml
# systemd-run で cgroup メモリ制限
sudo systemd-run --scope -p MemoryMax=3G -p MemorySwapMax=infinity \
  env SWAP_LABEL=2G MEM_SIZE_MB=2800 python3 /tmp/benchmark.py
```

### 結論

GitHub Actions では **swap サイズの直接的な影響を観測するのは難しい**。
正確な検証には **低メモリの Linux VM** が必要。

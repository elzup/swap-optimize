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

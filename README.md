# Swap Size Benchmark

Linux の swap サイズがパフォーマンスに与える影響を検証する実験。

## 仮説

swap サイズが大きいとカーネルがより積極的に swap out を行い、逆にパフォーマンスが低下するケースがある。

## 検証方法

GitHub Actions (ubuntu-latest) で以下の条件で比較:

- **swap サイズ**: 1G / 2G / 4G
- **cgroup メモリ制限**: 2GB (`MemoryMax=2G`)
- **確保メモリ**: 2.8GB
- **ベンチマーク**: 40M回ループ + 1M回ランダムメモリアクセス

```bash
sudo systemd-run --scope -p MemoryMax=2G -p MemorySwapMax=infinity \
  python3 benchmark.py
```

## 結果

| Swap | ALLOC_TIME | BENCH_TIME | RAND_TIME | swap使用量 |
|------|------------|------------|-----------|-----------|
| 1G   | 23.14s     | 3.05s      | **40.64s** | 552Ki    |
| 2G   | 25.66s     | 3.03s      | 47.16s    | 944Ki    |
| 4G   | 30.57s     | 2.89s      | **50.80s** | 1.0Mi    |

## 結論

**小さい swap (1G) の方が約 25% 速い**

- swap が大きいとカーネルが積極的に swap out → I/O 増加
- メモリ制約のある環境では swap を小さくした方が有利なケースがある

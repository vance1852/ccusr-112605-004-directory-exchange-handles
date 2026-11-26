# 多目录原子换名与旧句柄读写

`examples/` 保存合成设备清册、二进制样本和两次各自从清册起步的记录。文件内容通过同名 `.bin` 样本给出，清册的 `payloads` 提供这些样本文件的实际长度和 SHA-256，可区分原件字节与不同的设备传输记录。

## 本地资料约定

`examples/catalog.json` 的 `inventory` 为已知设备、数据和合同。事件采用 JSON Lines，`time` 是到达记录端的时钟，同一时刻保持行顺序，`kind` 区分来源。字节位置从零起，起止范围左闭右开。操作请求、受理和实际设备结果是不同的来源事实。

entries 用 parent/name 表示目录项，同一个文件 id 的多条目录项是硬链接。handle_ttl 自断开起按时钟计。打开目录后 relative 以原目录身份为起始点。prepare 的 expect 与 target_expect 是初始名称所见的身份，null 表示原本不存在。exchange 是交换请求，不是已经修改的目录事实。字节额度只计物理正文，同卷的额外链接不重复计。

## 检查及浏览

使用 Python 3.11 和标准库，在项目根目录运行。

```sh
python3 fixture_io.py examples/shift.jsonl
python3 fixture_io.py examples/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具检查样本完整性并原样显示对应事件。加 `--kind` 可只看一种记录。

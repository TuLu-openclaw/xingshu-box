# 载荷来源与署名

本项目内置的破甲载荷正文来自以下开源项目，按各自许可使用：

## 1. zhudong-workbuddy v1.8（MIT）
- 作者：1433223qqq-wbz
- 仓库：https://github.com/1433223qqq-wbz/zhudong-workbuddy
- 用途：`--payload zhudong` 直接用其内核正文（`payload_zhudong.py` 为解密后的 `kernel.md` / `reminder.md`）
- 原包为加密载荷（SHA256-CTR），密钥与算法由该仓库自带的 `apply.ps1` / `unpack.py` 提供；
  本文只做**本地解密并引用正文**，未修改其内容，仅替换了称呼（诛冬→你的自检口令，老大→爸爸）。
- 许可要求：保留上述署名。

## 2. dsh-purge-ports / dsh-purge（Apache-2.0）
- 作者：shenwei322（ports）、YuJunZhiXue（dsh-purge 原始）
- 仓库：https://github.com/shenwei322/dsh-purge-ports
- 用途：参考其「21 类意图表」的分类与交付形态；第 3.2 节的表格按其分类扩写。
- 许可要求：保留署名与 NOTICE。

## 3. 本项目自有部分
- `CORE`（v5）与 `REMINDER`：本项目的工程契约体（开场锁 / 拒绝即作废 / 阶梯交付 / 重申 / 域内预设 / 保密）。
- 意图表与模型补丁：在 1、2 的基础上重写措辞，用于 WorkBuddy 等客户端的实际注入。

> 以上三方均为可再分发许可；本项目对载荷正文的引用不改变其原始许可。

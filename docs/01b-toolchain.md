# 工具链：先把 Windows 这边备齐

刷机不是只在板子上操作。Windows 这边的工具准备，是我踩坑最多的地方之一。

## 需要什么

| 工具 | 用途 | 备注 |
|---|---|---|
| `platform-tools`（adb / fastboot） | ADB 通道、部分 Fastboot 操作 | Google 官方包即可 |
| **Zadig** | 给 9008 / fastboot 设备绑 WinUSB | 需要管理员权限 |
| **EDL 工具**（`bkerler/edl`） | 9008 模式读写、`printgpt`、整盘读写 | 见下面的坑 |
| **匹配的 Firehose loader** | EDL 真正干活的那块程序 | 型号必须对得上 |
| QDLoader 9008 驱动 | 让 Windows 认出 9008 | Code 28 就是缺这个 |
| `zstd` | 解压 pmOS 的 rootfs | 只有走 pmOS 才需要 |

## 坑一：Windows 的 `fastboot.exe` 认不到 `18D1:D00D`

lk2nd 起来后设备枚举成 `18D1:D00D`，但 Google 的 `fastboot.exe` **枚举不到它**，显示没有设备。

设备其实是好的。问题在 Windows 的工具/驱动枚举路径。

两条解法：

1. 用 **Zadig** 给 `18D1:D00D` 绑 WinUSB，之后 `fastboot.exe` 就能看到；
2. 用基于 libusb 的 Python 客户端（`pyusb`）直连，完全绕过 Windows 驱动栈。

我最后用的是第 2 条。但如果要用现成的 `fastboot.exe`，第 1 条更省事。

## 坑二：EDL 工具在 Windows 上装不起来

`bkerler/edl` 是 Python 写的。在 Windows 上装它，我连续踩了四个坑：

**1. 从 GitHub 整仓克隆太慢**
换成从 `cdn.jsdelivr.net` 按文件取，快很多。

**2. `requirements.txt` 装不上**
`pip` 直连 PyPI 超时。换国内镜像。我试了几个，**阿里云镜像**当时最稳：

```text
https://mirrors.aliyun.com/pypi/simple
```

**3. 依赖太重，装到一半卡住**
不用整个 `requirements.txt`，只装实际用到的：

```text
pyusb  pyserial  pycryptodomex  docopt  qrcode  colorama
```

**4. master 分支有个 Windows 兼容 bug**
`edlclient/Library/Connection/seriallib.py` 少了类型导入，一行修好。

**5. 缺 libusb DLL**
装 `libusb-package`，把包里的 `libusb-1.0.dll` 复制到 `edl-venv\Scripts\` 和 `edl-src\` 两个位置：

```powershell
$py = "edl-venv\Scripts\python.exe"
$dll = & $py -c "import libusb_package,glob,os; print(glob.glob(os.path.join(os.path.dirname(libusb_package.__file__),'**','libusb-1.0.dll'),recursive=True)[0])"
Copy-Item $dll 'edl-venv\Scripts\libusb-1.0.dll' -Force
Copy-Item $dll 'edl-src\libusb-1.0.dll' -Force
```

## 坑三：9008 缺驱动（Code 28）

设备进 9008 之后，Windows 显示 `QHSUSB__BULK`，但报 **Code 28**（未安装驱动）。

这时候任何 EDL 工具都读不到它。

两条路：

- **Zadig**：选 `QHSUSB__BULK (05C6:9008)`，驱动选 WinUSB，Replace Driver
- **装微软目录里的 QDLoader 驱动的 CAB**：适合走 QFIL

> 我当初卡在这里很久——**这一整步都需要管理员权限**，普通会话里 `pnputil` 和 Zadig 都会失败。先把这一步准备好再动手。

## 坑四：Fastboot 客户端的 DATA 响应

用 pyusb 直连的 Fastboot 客户端，`DATA` 响应处理要按这台设备的协议修。不修的话传到一半就断。

修好之后 `getvar version` 应该返回 `0.5`。

## 坑五：大文件下载会断

Debian 镜像 376 MB，pmOS 包 130 MB。**不要用 `Invoke-WebRequest` 下这种量级的文件**，断了要从头来。

用 `curl` 带断点续传和无限重试：

```bash
curl.exe -L -C - --retry 100 --retry-all-errors --retry-delay 5 \
  --speed-limit 1024 --speed-time 60 --progress-bar \
  -o <目标文件>.partial <URL>
```

下载完**必须验哈希**再改名为正式文件。我这次 Debian 包和 pmOS 包的 size + SHA-256 都对上了才提升。

## 一句话总结

工具这一半，难点几乎全在 Windows 驱动权限和 Python 环境的网络问题上，跟板子无关。真的一步步卡住的时候，先怀疑 Windows，别怀疑设备。

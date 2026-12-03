# gocryptfs 适用场景与安全边界

> 文档版本: v1.0
> 日期: 2026-12-03
> 状态: Draft
> 范围: gocryptfs v2.7.0 的项目定位、适用场景、威胁模型与部署约束
> 证据: 官方 README、MANPAGE、Threat Model、Cryptography、Reverse Mode、Comparison 文档，v2.7.0 源码（2026-12-03 抓取）；2017 年 v1.2 密码学设计审计；未做部署验证与性能复测
> 关联: https://github.com/rfjakob/gocryptfs

---

## 1. 结论

gocryptfs 是 Linux 上的文件级静态数据加密工具，核心适用面是“目录级加密 + 密文同步/备份”。

**最适合：**

- 云盘加密同步：Dropbox、OneDrive、Google Drive、Nextcloud、Syncthing。
- Linux 本机敏感目录：文档、照片、财务资料、密钥备份；配合 LUKS 保护系统盘。
- U 盘/移动硬盘/离线介质：Linux 为主，Windows 用第三方 cppcryptfs。
- reverse 模式 + rsync/rclone 的加密备份：密文视图确定性，rsync 友好。
- NAS/家庭服务器上的加密数据盘：单写者、可信管理员。

**强项：** 文件级加密、保留目录结构、rsync/云盘友好、顺序性能好、部署轻、MIT、CLI ABI 稳定。

**硬约束：** 元数据泄露、单 master key、单写者、FUSE 开销、无全局完整性/回滚保护、没有 FIPS 认证。

一句话：**gocryptfs 是保密层；全盘保护交给 LUKS/BitLocker/FileVault，完整性/快照交给 restic/borg，元数据隐藏交给 CryFS。**

### 1.1 适用性速查

| 场景 | 匹配度 | 结论 |
| --- | --- | --- |
| 云盘/网盘加密同步 | 很适合 | 密文放云盘，明文挂载点放云盘外；单写者；注意元数据泄露 |
| Linux 本机敏感目录 | 很适合 | 按需挂载；系统盘/swap 用 LUKS 等补齐 |
| U 盘/移动硬盘/离线介质 | 适合（Linux 为主） | ext4 功能完整；exFAT/NTFS 会丢 symlink/权限/xattr |
| 加密备份/异地备份 | 很适合 | reverse 模式 + rsync/rclone；只读密文视图 |
| NAS/家庭服务器加密盘 | 有条件 | 单写者、可信管理员；多挂载用 `-sharedstorage` |
| 团队共享/按人撤销 | 不适合 | 单 master key；改密码不换 master key；撤销要重新加密 |
| 全盘/系统盘/swap | 不适合 | 只覆盖指定目录；用块级加密 |
| 隐藏元数据/防篡改/高 IOPS | 不适合 | 文件大小/目录树/时间戳泄露；无全局完整性；FUSE 开销 |
| Windows/macOS 主用 | 谨慎 | Windows 靠第三方 cppcryptfs；macOS 为 beta |
| 合规/FIPS | 不适合 | 没有官方 FIPS 认证 |

## 2. 项目与机制

### 2.1 基本事实

| 维度 | 事实 |
| --- | --- |
| 形态 | FUSE 用户态文件系统；每个明文文件对应一个密文文件 |
| 实现/许可 | Go；MIT；v2.7.0（2026-11-11）；稳定的 CLI ABI |
| 平台 | Linux 原生；macOS beta；FreeBSD 基础支持；Windows 第三方 cppcryptfs；Android 第三方 DroidFS |
| 文件名 | AES-EME + 每目录 16 字节 DirIV；base64；明文名超过 175 字节用 `gocryptfs.longname.<sha256>.name` sidecar；最长 255 字节，路径 4095 字节 |
| 文件内容 | AES-256-GCM；4 KiB 块；每块 16 字节随机 nonce；AAD 为 file ID + block number；16 字节 tag |
| 可选算法 | XChaCha20-Poly1305（`-xchacha`）；AES-SIV（`-aessiv`，reverse 默认） |
| 密钥 | 随机 256-bit master key；`scrypt` 派生 KEK 包装后存 `gocryptfs.conf`；init 时打印 master key |
| reverse | AES-SIV 确定性加密；只读密文视图；file ID/block0 IV 由密文相对路径 SHA-256 派生 |
| 开销 | 18 字节文件头；每 4 KiB 块 32 字节（GCM，0.78%）或 40 字节（XChaCha，0.98%）；空文件 0 字节 |
| 功能 | 硬链接、xattr、symlink、fallocate 默认/KEEP_SIZE、fsync、ACL（`-acl`）；PUNCH_HOLE/zeroing 返回 EOPNOTSUPP |
| 性能 | 顺序约 482 MiB/s 写、944 MiB/s 读（v2.3.2，i5-3470，tmpfs）；小文件/元数据明显慢于 ext4 |
| 成熟度 | 2016 v1.0；2026 v2.7；约 4.8k stars；发行版打包；xfstests；2017 v1.2 密码学设计审计 |

### 2.2 密文布局

```text
<cipherdir>/
├── gocryptfs.conf          # 包装后的 master key + scrypt 参数 + feature flags
├── gocryptfs.diriv         # 根目录 DirIV（16B）
├── <encrypted dir>/
│   ├── gocryptfs.diriv
│   ├── <encrypted file>    # 18B header + 4KiB blocks
│   └── gocryptfs.longname.<sha256>.name
```

- 目录树 1:1 保留；云盘/rsync 可以直接按目录同步。
- 每个目录一个 `gocryptfs.diriv`；同名文件在不同目录得到不同密文。
- 明文名超过 175 字节时，密文文件用 `gocryptfs.longname.<sha256>` 存放，真实名放在 `.name` sidecar；备份必须包含 sidecar。
- `gocryptfs.conf` 含被 scrypt 包装的 master key；拿到它 + 弱口令可以离线爆破。
- 没有全局 manifest；文件之间、目录之间没有整体认证。

### 2.3 加密与密钥

- 口令 -> scrypt -> KEK -> 解包 master key；master key 是实际内容/文件名密钥。
- 文件名：AES-EME，输入是 16 字节 DirIV + 明文名；同一目录内确定性，跨目录不同。
- 内容：每 4 KiB 块独立 AES-GCM；随机 nonce；file ID + block number 做 AAD，块不能跨文件或跨偏移复制。
- 文件头：2 字节版本 + 16 字节随机 file ID；非空文件 18 字节。
- reverse：file ID 和 block0 IV 由密文相对路径 SHA-256 派生；AES-SIV 不需要随机 nonce，同一路径同一内容密文稳定，rsync 友好。
- `-passwd` 只换 KEK，不换 master key；撤销访问要重新加密。
- `-fido2` 可用硬件令牌替代口令保护 master key；丢失令牌需 master key 恢复。
- master key 在 init 时只打印一次；`gocryptfs.conf` 损坏时可用 master key 恢复。

### 2.4 性能与开销

- 顺序吞吐高；小文件/元数据受 FUSE 每操作开销限制。
- 基准（v2.3.2，i5-3470，tmpfs）：streaming write 482 MiB/s，read 944 MiB/s；解压 `linux-3.0.tar.gz` 10.9s（ecryptfs 3.9s）；`ls -lR` 2.0s（ext4 0.5s）；删除 2.4s（ext4 0.7s）。
- 4 KiB 块加密意味着随机写会重写整个块；云盘块级同步只传变化块，文件级同步会重传整个文件。
- 无压缩/去重；密文不可压缩；小文件开销比例高（1 字节文件 51 字节）。
- 无 AES-NI 时用 `-xchacha` 或 OpenSSL 后端；慢速云存储可 `-serialize_reads`（吞吐 <70 MB/s）；`-kernel_cache` 在共享存储下慎用。
- 当前 v2.7 只实现 `FALLOC_DEFAULT`/`FALLOC_FL_KEEP_SIZE`；PUNCH_HOLE/zeroing 返回 `EOPNOTSUPP`，数据库/VM 镜像的空间回收会受影响。

## 3. 适用场景

### 3.1 云盘加密同步

```text
本地明文挂载点 ~/plain     云盘同步目录 ~/cloud/cipher
        │                         │
        └── gocryptfs mount ──────┘
                                  │
                          Dropbox/OneDrive/Nextcloud
```

```bash
mkdir -p ~/cloud/cipher ~/plain
gocryptfs -init ~/cloud/cipher
gocryptfs ~/cloud/cipher ~/plain
# 使用完
fusermount -u ~/plain
```

**为什么适合：**

- 云盘只看到密文文件和目录；文件名/内容加密。
- 目录结构保留，同步工具可以按目录增量同步；修改一个 4K 块只改对应密文块。
- 不需要服务端支持加密。

**约束：**

- 单写者：同一份密文同时只让一个 gocryptfs 实例写；换机器前卸载并等同步完成。
- `-sharedstorage` 面向支持 POSIX 字节范围锁的共享存储；云同步客户端通常不遵守这些锁。
- 保留 `.diriv`、`.name`；同步冲突用 `-badname` 显示；路径限制用 `-longnamemax`。
- 云服务商能看到文件大小、目录树、时间戳、4K 写入位置；主动攻击见第 5 节。
- 备份 `gocryptfs.conf` + master key；不要把 master key 放进云盘。

### 3.2 Linux 本机敏感目录

```bash
gocryptfs -init ~/.secrets-cipher
gocryptfs -idle 10m ~/.secrets-cipher ~/secrets
```

- 适合文档、照片、财务、密钥备份；按需挂载，空闲自动卸载。
- 系统盘/swap/tmp/浏览器缓存不在保护范围；整机丢失用 LUKS/BitLocker/FileVault。
- 默认挂载点只对挂载用户开放（manpage 说内核会阻止其他用户，包括 root）；`-allow_other` 才放开，需要 `user_allow_other`。
- 默认 `nosuid,nodev`；需要 suid/dev 时显式开启并评估风险。

### 3.3 U 盘/移动硬盘/离线介质

- 密文放 ext4 功能最完整；exFAT/NTFS 可用，但 symlink、权限、xattr 受底层 FS 限制；必要时 `-force_owner`。
- Windows 用 cppcryptfs；macOS 为 beta；跨平台团队优先 VeraCrypt/Cryptomator。
- 适合便携加密档案；不适合启动盘。
- 丢失/被盗场景：强口令 + 离线 master key 备份；不要在同一介质上放 master key。

### 3.4 reverse 模式加密备份

```text
/srv/plain (明文源)
      │
      ├── gocryptfs -reverse /srv/plain /mnt/cipher (只读密文视图)
      │
      └── rsync -a --delete /mnt/cipher/ backup@remote:/backup/
```

```bash
gocryptfs -reverse -init /srv/plain
gocryptfs -reverse /srv/plain /mnt/cipher
rsync -a --delete /mnt/cipher/ backup@remote:/backup/
```

**为什么适合：**

- AES-SIV 确定性：同一路径、同一内容在多次备份中密文稳定，rsync 只传变化文件/块。
- 备份工具看到的是密文；远端不需要 gocryptfs。
- 只读视图；源目录保持明文，保护的是备份目的地。
- reverse 视图暴露虚拟 `gocryptfs.conf`，备份自包含；自定义 `-config` 不暴露，需单独备份。
- 用 v2.5.0+；旧版本有 reverse 文件名不可解密 bug。
- `-exclude`/`-exclude-wildcard` 排除缓存/临时文件；源端仍需访问控制。

### 3.5 NAS/家庭服务器加密盘

- 密文放 NAS，gocryptfs 在客户端挂载；单写者最稳。
- 多客户端同时挂载用 `-sharedstorage`（v2.7 起字节范围锁）；性能下降、不能创建硬链接，官方说明测试不如单挂载充分。
- NAS/服务器 root 在挂载期间可以以挂载用户身份读明文；适合个人/小团队 + 可信管理员。
- 无人值守：`-passfile`/`-extpass` + 权限 0400 + fstab `nofail`；高安全场景用 LUKS+TPM/Clevis。
- 不要把 gocryptfs 叠在 rclone mount 上；双重 FUSE 性能和锁语义都复杂。

## 4. 需要换方案的场景

| 场景 | 更合适的选择 | 原因 |
| --- | --- | --- |
| 全盘/系统盘/swap/临时文件 | LUKS/dm-crypt、BitLocker、FileVault、VeraCrypt | 块级加密覆盖所有文件与元数据；gocryptfs 只覆盖指定目录 |
| 隐藏文件大小/目录结构/访问模式 | CryFS；需要否认性时 VeraCrypt 隐藏卷 | gocryptfs 保留目录树、精确文件大小、时间戳/权限，且不做大小填充 |
| 防篡改/可回滚/可验证备份 | restic/borg + 快照/签名清单 | GCM 能发现块内容改动，但挡不住块回滚、截断、清零、删除、重命名/交换；没有全局 manifest |
| 多用户/团队共享/按人撤销 | 服务端加密协作系统、按用户密钥的方案、每人独立容器 | 单 master key；改密码不换 master key；撤销要重新加密；root/管理员挂载期间可读 |
| 数据库/VM/容器/高 IOPS | LUKS 或存储层加密 | FUSE 每操作开销、缺 PUNCH_HOLE、随机 IOPS 低；容器可能没有 `/dev/fuse` |
| Windows/macOS 为主 | Cryptomator、VeraCrypt | Windows 靠第三方 cppcryptfs；macOS 为 beta；跨平台 GUI 方案更稳 |

## 5. 威胁模型与安全边界

### 5.1 对手模型

| 对手 | 能力 | 结果 |
| --- | --- | --- |
| Eve | 单次密文快照，只读 | 内容/文件名保密（强口令）；文件大小指纹可识别已知目录；无全局完整性 |
| Dragon | 持续读写密文，实时看到变化 | 内容/文件名保密；看到 4K 写入位置；可回滚块、清零、截断到 4K、删除、重命名/交换、DirIV 投毒 |
| Mallory | 读写密文 + 读写挂载点中一个子目录 | 机密性完全失守；不要导出挂载点子目录 |
| 本地恶意进程/root | 挂载期间访问明文 | 无保护；gocryptfs 只防静态数据 |
| 离线口令猜测 | 拿到 `gocryptfs.conf` | scrypt 增加成本；强口令/FIDO2 必要 |

### 5.2 元数据泄露

- 精确文件大小（密文大小可逆推）；目录树、文件数量、文件类型。
- 时间戳、权限、属主（chmod/chown/utimens 直接作用在密文 inode 上）。
- 稀疏洞；4K 粒度写入位置；符号链接目标长度；xattr 存在性/长度。
- 已知目录的文件大小指纹（例如专辑、软件安装目录）。
- `-deterministic-names` 主动泄露跨目录同名关系；DirIV 被替换也可泄露同名关系。
- 没有大小填充；没有隐藏卷/否认性。

### 5.3 完整性边界

- 每个 4K 块有 GCM tag；AAD 绑定 file ID + block number；块不能跨文件/跨偏移复制。
- 攻击者可回滚同一文件同一偏移的旧块、清零块（稀疏洞 passthrough）、截断到 4K 边界、删除文件、重命名/交换文件。
- 文件内容不与文件名绑定（为了原子 rename），所以交换文件不会在读取时报错。
- 没有全局 manifest/版本号；回滚整个目录到旧快照无法检测。
- v1.3 修复了 file ID poisoning 和 GCM/EME 同密钥问题；上述主动攻击限制仍在。
- 2017 年 v1.2 审计结论：被动对手机密性优秀；能改密文且能读挂载点子目录的主动对手无安全性；仅能改密文、不能读挂载点的主动对手，内容保密但完整性不完美，至少有一种完整性缺陷会导致机密性破坏。

### 5.4 密钥与审计

- master key init 时打印一次；`gocryptfs.conf` 存 scrypt 包装后的 master key；两者都丢不可恢复。
- `-passwd` 只换 KEK；`gocryptfs.conf.bak` 是旧配置备份，验证新口令后删除。
- `-fido2` 用硬件令牌替代口令保护 master key；需 fido2-tools；丢失令牌用 master key 恢复。
- 公开审计是 2017 年 3 月的两天密码学设计审计（v1.2）；排除依赖、reverse 模式和实现代码；不是完整代码审计。
- 没有官方 FIPS 认证；合规场景需额外评估。
- 使用 v2.7.0+：sharedstorage 字节锁、reverse longname/xattr 修复、macOS Unicode 规范化。

## 6. 部署与运维清单

### 6.1 初始化与挂载

```bash
mkdir -p cipher plain
gocryptfs -init cipher
gocryptfs cipher plain
fusermount -u plain
```

- 记录 init 打印的 master key，离线保存；不要把 master key 和密文放一起。
- 需要其他用户访问：`-allow_other`；需要固定属主：`-force_owner`。
- 自动卸载：`-idle 10m`；开机挂载：fstab + `-passfile`/`-extpass` + `nofail`。
- 文件系统特性：ext4/APFS 优先；exFAT 会丢 symlink/权限/xattr。

### 6.2 云盘/同步

- 密文目录放云盘，明文挂载点放云盘外。
- 同一份密文单写者；换机器前卸载并等同步完成。
- 保留 `.diriv`/`.name`；冲突文件用 `-badname` 显示；路径限制用 `-longnamemax`。
- 备份 `gocryptfs.conf` + master key；恢复后 `gocryptfs -fsck`（只检查，不修复）。

### 6.3 备份/恢复

- 备份密文目录 + config + master key；定期做恢复演练。
- reverse 模式用 v2.5.0+；排除缓存/临时文件；自定义 config 单独备份。
- 备份一致性：先快照（LVM/ZFS/btrfs）或卸载，再备份；避免写入中备份。
- `-fsck` 发现损坏返回 26；没有修复能力，依赖备份。

### 6.4 性能调优

- 无 AES-NI：`-xchacha` 或 OpenSSL 后端。
- 慢速云存储：`-serialize_reads`（吞吐 <70 MB/s）。
- 路径限制：`-longnamemax` 62–255；越低越多 `.name`，目录列表越慢。
- 同步冲突：`-deterministic-names`（接受同名泄露）；`-badname`。
- 共享存储：`-sharedstorage`；共享存储下慎用 `-kernel_cache`，避免读到陈旧数据。
- 不要叠在 rclone mount 上。

### 6.5 安全加固

- 强口令/FIDO2；master key 离线；config 权限收紧。
- 默认 `nosuid,nodev`；`-allow_other` 仅在必要时。
- 不导出挂载点子目录给不可信用户。
- 不用 `-zerokey`（仅测试）。
- 从发行版/签名 release 安装；关注 v2.7+。

## 7. 选型对照

| 需求 | 首选 | 说明 |
| --- | --- | --- |
| Linux 目录级加密 + 云盘/U 盘 | gocryptfs | 文件级、保留结构、rsync 友好 |
| 整机/系统盘/swap | LUKS/BitLocker/FileVault | 块级、全量、性能最好 |
| 隐藏文件大小/目录结构 | CryFS | chunked storage 混淆大小 |
| 防篡改/快照备份 | restic/borg | 认证加密、去重、快照 |
| 跨平台 GUI/团队 | Cryptomator/VeraCrypt | Windows/macOS 更稳；Cryptomator 会扁平化目录，部分同步工具需注意 |
| 云原生无挂载 | rclone crypt | 直接对接云存储 |

## 8. 参考

- 仓库: https://github.com/rfjakob/gocryptfs
- 项目主页: https://nuetzlich.net/gocryptfs/
- Threat Model: https://nuetzlich.net/gocryptfs/threat_model/
- Cryptography: https://nuetzlich.net/gocryptfs/forward_mode_crypto/
- Reverse Mode: https://nuetzlich.net/gocryptfs/reverse_mode/
- Comparison: https://nuetzlich.net/gocryptfs/comparison/
- MANPAGE: https://github.com/rfjakob/gocryptfs/blob/master/Documentation/MANPAGE.md
- 2017 Audit: https://defuse.ca/audits/gocryptfs.htm

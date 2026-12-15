```yaml
title: StarRocks Python Client 开发环境搭建与测试跑通
date: 2026-12-10
draft: false
description: 记录 Windows 上 StarRocks Python Client 的完整开发环境搭建过程及常见坑。
version: v1.0
```

想给 StarRocks Python Client 提 PR，第一步是让测试能跑起来，而不是写代码。本文讲三件事：怎么起StarRocks集群（docker），装包，以及单元测试跑通。

有2个点容易出问题。README 里说照测试节起集群——读完全文没有一个 `docker` 命令，起法在官方 quickstart。pytest 报 1924 passed——这不等于 1924 个测试都"成功"，里面含预期失败的项。

## 一、先让测试有个能连的集群

客户端本身简单，卡点在测试环境：README 要求每个测试都对着运行中的 StarRocks 跑，要先有一个能连的真实集群。"能连"指本地 1 FE + 1 BE 的单机集群，真实运行，不用 mock，也不要求多节点。

### 起集群的七个动作

动作在 Windows 上做，全程用 Docker Desktop。

1. **装机前置**：BIOS 开虚拟化，装 Docker Desktop，安装时勾 WSL2 后端、不勾 Windows Containers（StarRocks 是 Linux 镜像，勾了反而跑不起来）。服务协议必须 Accept，Docker Hub 登录可以跳过。WSL 首次启动会让你建 Unix 用户，用户名密码自己定，输密码时屏幕不回显是正常的，不是卡死。
   - 预期输出：Docker Desktop 能打开，左下角显示 Linux containers 模式。
2. **资源配置**：WSL2 的内存走 `C:\Users\<用户名>\.wslconfig`，不在 Docker Desktop 的界面里调。默认取物理内存的一半（16G 机器分到 8G），动态分配、带回收，不会常驻占满。StarRocks 要求 4G，默认就够，通常不用建这个文件。
3. **换源**：国内网络连不上 `registry-1.docker.io`。在 Docker Desktop → Settings → Docker Engine 里加 `registry-mirrors`，填 `docker.1ms.run` 或 `docker.m.daocloud.io`，Apply & Restart。
   - 预期输出：重启后 `docker pull` 不再报连接超时。镜像站会变，这份清单是 2026-11 实测的，时效不保证，URL 末尾别加 `/`。
4. **拉镜像**：`docker pull starrocks/allin1-ubuntu`。国内走代理前缀时写 `docker.1ms.run/starrocks/allin1-ubuntu`。这一步只为单独看下载进度，`docker run` 本身会自动 pull。
5. **起容器**：`docker run -p 9030:9030 -p 8030:8030 -p 8040:8040 -itd --name quickstart starrocks/allin1-ubuntu`。一个 allin1 容器就是 1 FE + 1 BE。
6. **验活**：等约一分钟，让 FE/BE 异步初始化。进容器自带的 mysql（本机不用另装）：`docker exec -it quickstart mysql -P 9030 -h 127.0.0.1 -u root`，然后执行两条 `SHOW PROC '/frontends'\G` 和 `SHOW PROC '/backends'\G`。
   - 预期输出：frontends 和 backends 两处都出现 `Alive: true`（核对版本 4.2.0）。看到这两行，这一层就通了。
7. **收尾**：不用时 `docker stop quickstart`，停而不删、数据留存；下次 `docker start quickstart` 原样恢复，不必重新 pull。

`docker exec` 是直接在容器里跑一条命令，这里跑的是 mysql，不一定非要进 bash。

### 这一层为什么会卡

**镜像拉不下来**是网络问题。公共加速站多数已关停，免费节点常显示"繁忙"，加上第三方仓库的 `starrocks/allin1-ubuntu` 未必被缓存。留后手：代理前缀不行就换官方 `registry.starrocks.io`。换源失败的排查入口在 Docker Engine 的日志里，不是容器日志。

**容器起不来**多是安装时选错了模式。WSL 是装 Docker Desktop 时自动装的，别手动 `wsl --install`（只有验证失败才拿它兜底）。Windows Containers 要取消勾选。Docker Desktop 没有中文界面，也不用去汉化——要敲的是命令行，跟界面语言无关，替换 `app.asar` 第三方包还有崩溃风险。

**看着像卡死**其实没坏。建 Unix 用户时密码不回显、8G 内存上限看着吓人（它是上限不是常驻，带 `autoMemoryReclaim` 和 `vmIdleTimeout` 回收，不会挤爆 IDE 和浏览器），这两处别去"修"。

出处：起集群的官方 quickstart（中文站「使用 Docker 部署 StarRocks」，单容器用 `starrocks/allin1-ubuntu`）；客户端协作指南 `cursor.md` 与实际 README 不一致时，以 README 和 `pyproject.toml` 为准。

## 二、装包到底装了什么

装包命令只有几行，但"装了却 import 不到"和"改了代码不生效"都出在这里。

### 装包四步

命令在 `contrib\starrocks-python-client` 目录执行。这是 monorepo，别在仓库根建 venv，也别在子目录 `git init`（git 仍属根仓库）。

1. **Python 版本**：项目要求 `>=3.10,<3.15`（`pyproject.toml` 原文）。本机 3.9 不满足，装 3.12.10 64 位安装包，勾 `Add python.exe to PATH`，装完新开窗口 `python --version` 确认。3.12.16 页面只提供源码包、Windows 装不了，3.12.10 是 3.12 最后一个带二进制安装包的版本【口径：截至本文写作时；来源：python.org 下载页】。别用 Microsoft Store 的 Python，也别下 ARM64 或 embeddable package（没有 pip）。
2. **建 venv**：`cd /d D:\code\starrocks\contrib\starrocks-python-client`（CMD 跨盘符要加 `/d`），再 `python -m venv .venv`。`.venv\` 只影响当前目录，不碰系统 Python。
3. **激活**：CMD 用 `.venv\Scripts\activate.bat`。PowerShell 的 `Activate.ps1` 会报执行策略错，要改用执行策略绕过或用 CMD。成功后提示符前多 `(.venv)`，且只对当前窗口生效，新开窗口要重做。自检别靠看提示符：`python -c "import sys; print(sys.prefix)"`，输出以 `\.venv` 结尾才对。
4. **装包**：`pip install -e ".[test]"`。**引号必须加**——PowerShell 里 `[` `]` 有特殊含义，不加会解析出错。README 原文就是带 `".[test]"` 的简写版 `pip install -e .` 不够，那样到跑测试时还得补装 test 依赖。

预期输出：`python -c "import starrocks; print(starrocks.__version__)"` 打印 `1.3.5`。

### 一条命令做了三件事

`pip install -e ".[test]"` 装完，`.venv\Lib\site-packages` 这一个目录里多出三样东西：

| 做了什么 | 产物 | 作用 |
| --- | --- | --- |
| 装依赖 | 各种包目录 | pip 读 `pyproject.toml` 解析依赖树，不是照抄清单。直接依赖 10 个（运行时 5、test 5），实际装出 21 个，多出的是传递依赖（`greenlet` 来自 SQLAlchemy、`Mako` 来自 Alembic、`execnet` 来自 pytest-xdist 等） |
| 注册指针 | `__editable__.starrocks-1.3.5.pth` | 文本文件，内容是一行源码目录绝对路径，不是软链接。解释器启动时 `site` 模块扫 `*.pth`，把路径追加进 `sys.path`，于是 `import starrocks` 找到的是你 clone 的源码 |
| 写元数据 | `starrocks-1.3.5.dist-info\` | 版本号 + 依赖记录，`pip show` / `pip list` / `pip uninstall` 靠它认包。少了它，editable 装的包会"装了却卸不掉" |

**依赖装进去（真副本），项目挂上去（指针 + 身份证）**。这套可编辑安装的机制叫 PEP 660【口径：pip 21.3 起支持；来源：peps.python.org/pep-0660 与 pip changelog】，`.pth` 是 setuptools 的一种实现，标准也允许 symlink 或 proxy；`dist-info` 是 wheel 的通用结构，不是 editable 独有。

指针这一条最关键：改源码立即生效、不用重装。第二篇改源码提 PR 时，就靠它让改动当场被测试看到。

### 三条验证法

不看界面、直接用命令确认装对了：

- `pip show starrocks`：`Location:` 指向 `.venv\Lib\site-packages`（指针和元数据所在），`Editable project location:` 指向 `D:\code\starrocks\contrib\starrocks-python-client`（真代码所在）。两行分开，正是"装包位置"和"源码位置"一致的证据。
- `python -c "import starrocks; print(starrocks.__file__)"`：指向 clone 目录下的 `starrocks\__init__.py` 才对。
- `python -c "import sys; [print(p) for p in sys.path]"`：源码目录出现在列表里。Windows 下路径是大写 `Lib`、没有 `lib/python3.12/` 那一层，那是 Linux/macOS 的结构。

顺带两条边界：`asyncmy2` 在 PyPI 有 Windows 预编译 wheel，不用装 C++ Build Tools；提交前跑一次 `git status`，别让 `.venv\` 被 `git add .` 带进去。

## 三、怎么判断真的跑通了

pytest 全绿不等于环境没问题，failed 为 0 也不等于所有测试都"成功过"。

### 先离线，再全量

先跑离线子集：`pytest test/sql test/unit --db offline`。它走内存 SQLite，不需要集群，几十秒到分钟级。这一步的作用是把环境问题隔离出去——离线能过、全量不过，问题多半在集群或连接；离线都不过，问题在依赖或环境本身。

全量在 `contrib\starrocks-python-client` 目录、venv 已激活时跑 `pytest`。`pyproject.toml` 默认起 4 个 xdist worker，每个 worker 从配置的库自建一套同名库、跑完删掉，互不干扰；想串行加 `-n0`。

预期输出（2025-12-10 实测）：`1924 passed, 793 skipped in 148.14s`，0 failed、0 error【口径：本机 16G / Docker Desktop / 单 BE allin1，覆盖 `test/sql`、`test/unit`、`test/integration`、`test/system`、SQLAlchemy dialect 套件、Alembic 套件；来源：本地实测】。

### 这个结果怎么读

判定看两样：0 failed / 0 error，且没有 unexpected pass 报警。README 的原文规则是：已知 bug 的测试用 `fails_on` 或带条件的 `fails_if` 标记并写明原因，按预期失败时**被报为 passed**，等 bug 修好会以 `unexpected pass` 暴露。所以 1924 这个数里含预期失败项，属正常。想看每条"预期失败"及其原因，跑 `pytest -n0 -s`（串行加透传输出，xdist worker 不会透传单测输出）；全量串行会拖到八分钟以上，只在排查时用。

793 skipped 也正常。StarRocks 不支持的特性（事务隔离级别、外键、序列、部分 DDL 反射等）官方主动跳过，README 原文写的是 "Tests that StarRocks itself cannot support are skipped."。这类引擎 skip 四成上下是常态，不用当故障查。

### 三层依次打通

集群能连、包装对、测试判定读得懂这三层依次打通，缺一层后面就断。

缺第一层，全量测试连不上 `localhost:9030`；缺第二层，`import` 不到正确的包，或改了代码不生效；缺第三层的判定口径，看到 passed 就以为万事大吉，把预期失败或引擎跳过误读成故障。

### 两个终端别混

`docker exec -it quickstart mysql ...` 进的是**容器内**，那是 Linux 环境，没有你的 venv 和源码；`pytest` 必须在 **Windows 宿主**的 CMD 里跑。敲之前先看提示符：容器内是 mysql 提示符，宿主是 `(.venv)`。

另外三条：venv 激活每个新窗口都要重做；别同时跑两个串行 `pytest`（`test/system` 把 Alembic 脚本放在 `scratch` 目录，xdist 下是 `scratch_`，会互相打架）；全量前确认容器是 `Up` 状态——但离线子集不需要容器，容器没起也能跑，正好用来分辨"环境坏了"还是"集群和测试红了"。

## 四、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| README 里找不到起集群的命令 | 起法在官方 quickstart，不在客户端 README | 按第一节的 Docker 步骤走 |
| `setup.py` 里没有依赖 | 依赖在 `pyproject.toml`，`cursor.md` 那句滞后 | 照 `pyproject.toml` 和 README |
| PowerShell 激活 venv 报错 | 执行策略限制 | 换 CMD 的 `activate.bat`，或临时绕执行策略 |
| `pip install -e .[test]` 解析出错 | PowerShell 把 `[` `]` 当特殊字符 | 写成 `".[test]"` |
| 3.12.16 没有 Windows 安装包 | 该版本只发源码包 | 用 3.12.10【口径：python.org 下载页】 |
| `test/system` 建表类全红 | 漏了单副本配置 | 跑 `ADMIN SET FRONTEND CONFIG ("default_replication_num" = "1");`，原文是条件建议（small shared-nothing cluster），单 BE 场景下是硬前提 |
| CMD 切目录到 D 盘失败 | 少了 `/d` | `cd /d D:\...`（PowerShell 不需要） |
| 不知道 import 的是不是源码 | editable 装包挂的是指针 | 看 `__file__` 和 `Editable project location` 两处 |
| 1924 passed 仍有测试"没成功过" | `fails_on` 项预期失败时报 passed | 看有没有 unexpected pass，不要只数 failed |
| 793 skipped 看着很多 | 引擎不支持项被官方主动跳过 | 正常，不用处理 |

## 五、小结与下一篇

判断标准：**集群能连、包装对、测试判定读得懂，三层依次打通才算跑通**。卡点通常在第一层，这条对第一次提 PR、在 Windows 上从零搭的开发者尤其成立。

editable 挂的是指针，改源码立即生效，这是下一篇的前提。第二篇讲怎么给这个项目提第一个 PR，从改一行文档，到改源码提代码 PR；后者靠这里挂好的指针，让改动当场被测试看到。

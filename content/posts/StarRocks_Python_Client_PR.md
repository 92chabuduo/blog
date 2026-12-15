```yaml
title: 给 StarRocks Python Client 提第一个 PR
date: 2026-12-11
draft: false
description: 以两个真实 PR 为例，讲清给开源项目提 PR 的流程、查重定靶、CI 排查和 Design First 加失败测试的代码改动方法。
version: v1.0
```

环境跑通后，下一步是提一个 PR。本文讲两个：改一行文档的 PR，和从失败测试写到实现的代码 PR。两个 PR 走同一套流程，差别在改动量。

PR 创建后常看到「Merging is blocked」。红色的检查项分两类：DCO、backport、title-check、diff 污染能自己修；workflow 批准和两位 reviewer 的 approve 只能等。把这两类分开，就不会把正常等待当成失败去折腾。

## 一、提 PR 的固定动作

从定靶到等评审，动作是固定的。两个 PR 都走了这一套，只是第二个在"改动"这一步多做设计、测试、反证。

四个分支角色要先分清，否则 push 会推错地方：

| 角色 | 作用 |
| --- | --- |
| `upstream/main` | 只读源，官方主干 |
| 本地 `main` | 镜像主干，不放自己的改动 |
| 工作分支 | 唯一操作台，改动和 commit 都在这里 |
| `origin/工作分支` | fork 上的 push 目标，PR 从它发出 |

开工顺序是 fetch upstream → 本地 main 快进 → 从 main 切工作分支。顺序反了，官方提交会被合进工作分支。PR 期间主干又前进，才回 main 同步一次，再 rebase 工作分支；平时不在工作分支上 merge upstream。

固定动作按这个顺序：

1. **定靶**：只锁一个点。
2. **查重**：搜 issue 和 PR，确认没人做。
3. **开 issue**：写清复现、预期、实际，末尾写修复计划。
4. **建分支**：按上面的四角色顺序建。
5. **改动 + commit**：commit 一律带 `-s`，这是 DCO 要求。
6. **push + 提 PR**：描述照官方模板原文填，末尾写 `Fixes #<号>`。
7. **修 CI**：红色的先分能修和只能等。
8. **等评审**：两位有写权限的 reviewer approve，fork 的 workflow 要维护者批准。

CLA 在提 PR 前签一次，以后所有 PR 通用。入口是 cla-assistant.io/StarRocks/starrocks；填的邮箱要和 `git config user.email` 一致，否则 PR 可能被判未签。CLA 是网页签一次的法律协议，DCO 是逐 commit 检查，两者不是一回事。

## 二、第一个 PR：改一行文档

第一个 PR 改的是 `docs/usage_guide/tables.md:151`：类型清单里把 `INT` 改成 `INTEGER`。diff 只有一行。

### 怎么确认这一行真是笔误

一行文档的难处不在改，在确认该改。证据链分两层：

第一层看包内代码。`starrocks/__init__.py` 的 import 和 `__all__` 只有 `INTEGER`，`datatype.py` 里只有 `class INTEGER`，同页紧接的示例代码写的也是 `from starrocks import INTEGER`。清单里的 `INT` 跟这些对不上。

第二层绕缓存复核。从 raw main 实时取该行，确认仍是 `INT`；同步 upstream/main 后本地实测 `from starrocks import INT` 报 ImportError，`INTEGER` 正常。

两层对上，才动手改。第 154 行示例代码原本就是 `INTEGER`，它正是"151 是笔误"的最强证据，不要顺手改它——改了 diff 就从一行变两行。

### 查重和开 issue

查重分四组：`"from starrocks import INT"`、`"tables.md" INT`、同句 PR、PR 里搜 `"tables.md" INT`。第四组有 15 条，点开全是 docs frontmatter 和 description 的批量改，跟类型名无关。

再判断有没有更大的 issue 已经覆盖这一行，问三个问题：那个 issue 修完后这行会自动变对吗？根因是代码行为还是文档文本？它是否开放且明确收口这类问题？查到的几个候选 issue 三个都答"否"，所以另开新的。

仓库没有文档类模板，用 Bug report 模板：Steps / Expected / Real / StarRocks version。文档问题的 version 栏写 N/A，加一句客户端版本 1.3.5。正文按 PR 模板的 `Why I'm doing` / `What I'm doing` 写，末尾加一句愿意提 PR。issue 号是 #86718。

### 提交和修 CI

commit 消息写 `[Doc] Fix INT type name in Python client usage guide`，push 到 fork 的 `docs/fix-int-type`。

`.venv` 会显示成红色 untracked。在本地仓库根执行 `echo .venv/ >> .git/info/exclude` 忽略掉，这是本地设置不进 PR。不要改仓库的 `.gitignore`，也不要 `git add .`，否则 diff 里会多出第二个文件。

PR 创建后两项 CI 红了：

- **DCO 失败**：commit 消息缺 `Signed-off-by` 行。原因是 commit 命令漏了 `-s`。修法是 `git commit --amend -s --no-edit`，用 `git show --format=fuller --stat HEAD` 核对 Author 和 Signed-off-by 同名同邮箱，再 `git push --force-with-lease origin docs/fix-int-type`。amend 不改文件内容，只给消息加一行，但 sha 变了所以要 force；`--force-with-lease` 比裸 `--force` 安全。
- **backport-check 失败**：PR 描述用了简化的模板，缺 backport 两段。修法是在网页上编辑描述，补回 `## Checklist` 里的 backport 勾选项，以及 `## Bugfix cherry-pick branch check` 整段，把目标版本行都列出。

PR 描述必须照抄官方模板原文，不能简化——backport 两段缺一段就触发 CI 失败。模板默认把"行为变化"勾成 Yes，纯文档要手动改成 No。

## 三、第二个 PR：从红到绿

第二个 PR 改代码：`starrocks/dialect.py` 里建表和 ALTER 物化视图的 PROPERTIES，把 bool 值渲染成 Python 的 `True` / `False`，StarRocks 解析不了，要写成小写 `true` / `false`。这个 PR 多了设计、失败测试和反证。

### 定靶：issue open 不等于没人做

选靶时先撞了一次车。看 issue 列表，`#84673`（FILES format 丢 kwargs）是开放的，主题正好合适。我一度只看 issue 状态是 open 就选了它，被推翻——它有在途 PR #85880，作者已经认领，连 CHANGES 和使用文档一起在做，跟预定靶子重叠。

判据是查 issue 的 timeline 和 cross-referenced，找有没有关联的开放 PR。这次逐个核过四个 issue：#84673、#81613、#81609 都关联了在途 PR 或在推进的系列；#74563 看着像撞车，根因其实在 Java FE 侧，不是 Python client。

第一个 PR 从挑开放 issue 入手，这个做法到这里走不通——近期带 Python client 的开放 issue 只有两个，一个是自己的，一个撞车。所以自己扫文档和代码找靶，另走一套查重：精确搜 `is:pr` 加关键标识符，不只搜 issue；根因在哪一侧要分清；沙箱能离线验红的优先。

最后选了候选 D：同一文件里 FILES 的属性值渲染已经正确处理了 bool，建表和 ALTER MV 两处却漏了。典型"改了 A 漏改 B"。现有测试只测字符串值，没有 bool 测试，正好补上——沙箱离线就能验红，不用连集群。

按 CONTRIBUTING 的要求先开 issue 再提 PR。issue #86806 用 Bug report 模板，复现 SQL 是检出改动前的版本实测拿到的，不是推测：建表出 `"flag"="True"`，ALTER MV 出 `"flag" = "True"`。PR 描述写 `Fixes #86806`，合并时自动关 issue。自己发现自己提的 bug 不用留言 @ 维护者认领，正文写清修复计划就行。

### 设计先行，但不进仓库

官方要求先审测试再实现。设计稿写清四件事：改哪三处、bool 怎么渲染、哪些值要拒绝、错误怎么报。校验只接受字符串、数字、bool；None、bytes、Enum 报错，且错误只报类型不报值，避免把凭证打进日志。

设计稿最终不进仓库。`docs/design/` 里都是长期架构文档，描述系统怎么工作；这份是一次性修复方案，带行号、测试数、反证过程，仓库惯例是修复只进 `CHANGES.md`。设计稿留作 Design First 的练习素材，关键设计写进 PR 描述。

### 失败测试先行，再写实现

先加测试，跑出红。建表和 ALTER MV 各加两条 bool 断言，期望 `"flag"="true"`；再写四条校验用例，覆盖 None、bytes、Enum 被拒绝。本机跑出来 `2 failed`，差异正是 `"True"` ≠ `"true"`，和沙箱一致，说明环境对齐。

实现是把属性值渲染抽成一个模块级函数，统一 FILES、建表、ALTER MV 三处。bool 渲染小写，其余类型按校验规则处理。加上反证：把校验全删，八条用例全红；只删类型分支，六红两绿。反证有效，说明这些用例真的在守行为。

全量离线测试 955 passed【口径：基线 945 + 新增 10；本机 16G / Docker Desktop / 单 BE allin1，覆盖 test/sql、test/unit、test/integration、test/system 及两套官方套件；来源：本地实测】。FILES 那五条测试字节级不变。

### 两个新坑

**title-check**：标题用 `[Fix]` 被 CI 打回。合法前缀是 PR 模板 `What type of PR is this` 那七个词：`BugFix` / `Feature` / `Enhancement` / `Refactor` / `UT` / `Doc` / `Tool`，bugfix 要用 `[BugFix]`。第一个 PR 用 `[Doc]` 所以过了。标题是元数据、不在 commit 里，改标题不用重新 commit 和 push。

**diff 污染**：本机编辑器勾了"保存时格式化整个文件"，每次保存都把 `dialect.py` 按 Black 重排，PR 的 diff 从干净的 +34/-19 冲到 +215/-249，四百多行格式噪音把逻辑改动淹没。根因不是行宽——项目本来就是 120——是保存即重排整文件。修法是关掉保存时格式化，用干净文件覆盖，再 commit `-s` 和 push。

验证 diff 的基准要看 `upstream/main`，不是当前 HEAD。自己的 HEAD 已经是格式化版，裸 `git diff` 看到的是"撤销格式"的反向大改动，属预期；`git diff upstream/main -- <file>` 才是 PR 的最终真相。

## 四、哪些能自己修，哪些只能等

PR 报红后，先用这张表分一下，再决定动不动手。这是全文最省时间的一节。

| 现象 | 归属 | 怎么办 |
| --- | --- | --- |
| DCO 失败 | 自己修 | commit 补 `-s`，或 `--amend -s`，再 `--force-with-lease` push |
| backport-check 失败 | 自己修 | 描述补回官方模板的 backport 两段 |
| title-check 失败 | 自己修 | 标题前缀换成模板七个词之一，改标题不用重新 commit |
| diff 被格式噪音污染 | 自己修 | 关保存时格式化，用干净文件覆盖后重 push |
| `Review required` / `Merging is blocked` | 只能等 | 要两位有写权限的 reviewer approve |
| `N workflows awaiting approval` | 只能等 | fork PR 的 workflow 要维护者批准才跑 |
| pending checks | 只能等 | 排队等回报，不是失败 |

分完再看判定绿没绿。API 的 check-runs 会把同一 commit 的多轮运行都列出来，按时间戳取最新一轮：改标题前 13:43 那轮的 failure 是旧的，改完重跑 13:47 的 success 才算当前状态。也可以直接看 PR 网页显示。

剩下那三类"只能等"不用做，也不用反复刷。2–3 天没人理，再在 PR 里 ping 一次。

## 五、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| checkbox 在编辑框显示成 `- [x]` 字面文本 | 编辑框是 Write 视图 | 点 Preview 或提交后渲染成勾选框，`[x]` 是对勾不是叉 |
| WebFetch 抓 PR 正文丢勾选框 | 它把 `- [x]` 渲染成普通 `- ` | 用 GitHub API 拿 `body` 原文，才是逐字 markdown |
| 不知道标题前缀用哪个 | `[Fix]` 不在合法清单里 | 照模板七个词选，bugfix 用 `[BugFix]` |
| 同名 check 有多条结果 | API 列出同一 commit 的多轮运行 | 按时间戳取最新，或看 PR 网页 |
| 改标题后要不要重新 push | 标题是元数据，不在 commit 里 | 不用，直接改 |
| 自己提的 issue 要不要留言认领 | 认领那句针对认领别人已提的 issue | 自己提的写清修复计划即可，comment 可选 |
| PR 描述照模板抄还是简化 | 简化会漏 backport 两段，CI 失败 | 照抄官方模板原文 |
| 查 GitHub 查到 403 | 未登录 API 限流 60 次/小时 | 查重排前面一次做完，或登录 gh |

## 六、小结

提 PR 的门槛大多在流程，不在写代码。查重、CLA、DCO、CI 模板、评审等待，每一步都有不写出来就踩的坑；代码 PR 的主体仍是 Design First 加失败测试，流程只是最后一公里。

两条经验最值得带走。一条是定靶：从 issue 挑靶必查 timeline，issue open 不等于没人做，自己扫文档找靶则另走精确搜 PR 的查重。另一条是判绿：红色检查先分成能自己修和只能等，能修的修完 force push 自动更新 PR，只能等的不用折腾；判定按最新一轮时间戳，不按 API 列表里随便一条。

两个 PR 的链接是 [文档 PR #86725](https://github.com/StarRocks/starrocks/pull/86725) 和 [代码 PR #86808](https://github.com/StarRocks/starrocks/pull/86808)。

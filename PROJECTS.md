# 项目与版本总表（先看这里）

> 本仓库是个人开发/备份仓库：`Whiskey28/ahzx-wmt-svc`（本地 `/Users/whiskey/Projects/Github/Whiskey1028/ahzx-wmt-svc`）。
> 仓库里混有多个项目/版本，**动手前先确认分支**；不同项目不再混在一条分支里。
> 最近更新：2026-12-17

## 快速对号入座

| 项目 | 开发分支 | 基线 commit | 版本 tag | 对应镜像 |
|---|---|---|---|---|
| **征信报送自动化（2026）** | **`credit-report/main`** | `d389a33` | `credit-report/v1.9` → `53af329` | 内网线上 `wmt-server:v2`（手工改的 v1.9）；测试 `wmtserver:v1-9` |
| 内蒙普惠 PFB | `feat/pfb-api-c2` | `19bc79e` | — | — |

## 征信报送自动化（当前项目）

- **后端开发分支：`credit-report/main`**（本地 worktree：`/Users/whiskey/Projects/ahc/2026征信报送自动化/ahzx-wmt-svc`）
- 基线 commit：`d389a33`（2026-04-01，`Remove large zip files and update gitignore`；包含 v1.9 + 季报未完成代码，与前端 `dev@ba9b603` 对齐）
- 线上 v1.9 tag：`credit-report/v1.9` → `53af329`（2026-03-12，`feature:v1-9所有功能`）
- 对应前端：`git@codeup.aliyun.com:68e9c0f5df33344f193f3201/AHCCreditService/CreditService_Report_Web.git`，分支 `dev` @ `ba9b603`，部署路径 `/CreditServiceReport/`
- 业务模块：`wmt-module-credit-report`
- 启用模块：`wmt-module-system`、`wmt-module-infra`、`wmt-module-credit-report`、`wmt-module-report`、`wmt-server`
- 启动模块：`wmt-server`，端口 `48080`，profile `creditlocal` / `creditahtest`，接口前缀 `/admin-api`
- 镜像说明：
  - 内网线上 `wmt-server:v2` = 在 `v1.9` 基础上**内网手工改的镜像**，没有独立源码 commit；以 `credit-report/v1.9`（`53af329`）为源码基线记录
  - 测试环境：`wmtserver:v1-9`（`2026征信报送自动化/上线/wmtserver1-9.tar`）
- 当前状态：仅个人维护，GitHub 上只由本人推送；暂不建公司远端仓库。多人开发/交接时，再从 `credit-report/main` 迁到公司 Codeup `AHCCreditService/CreditService_Report_Server`（未创建）

### 构建与镜像验证

```bash
mvn -DskipTests package                                      # 产出 wmt-server/target/wmt-server.jar
cd wmt-server && docker build -t wmt-server:<tag> .          # Dockerfile 基础镜像 eclipse-temurin:21-jre
docker save -o wmt-server-<tag>.tar wmt-server:<tag>
```

验证通过后临时 jar / 镜像 / tar 包删除，不入仓。

## 内蒙普惠 PFB

- 分支：`feat/pfb-api-c2`（2026-05-20，仅保留 PFB 相关模块）；与征信报送无关，不要混用

## 历史/遗留分支（不要直接用于新开发）

| 分支 | 说明 |
|---|---|
| `main` | 默认分支；征信报送 v1.9 起源 + 后续 TongWeb/国产化提交；`wmt-module-credit-report` 自 `fb4e2c7` 起被注释，混有 `application-nmlocal.yaml` |
| `dev` | 由 `main` 衍生（删 TongWeb/nmlocal 调整），内蒙线过渡分支 |
| `feat/pfb-api-c2` | 内蒙普惠 PFB-API，已精简模块 |

## 分支与版本规矩

1. 一个项目一条长期分支：`<project>/main`；需求/修复用 `<project>/feat/<slug>`、`<project>/fix/<slug>`，完成合回长期分支。
2. 不从 `main` / `dev` / 其它项目分支拉本项目分支；不整分支 merge `main`，公共更新用 `cherry-pick` 指定提交。
3. tag 不可移动、不可重打；每次发布/镜像对应关系必须登记到本表（镜像 ↔ tag ↔ commit ↔ 前端 commit）。
4. `credit-report/main` 必须保持 `wmt-module-credit-report` 处于启用状态（根 `pom.xml` 与 `wmt-server/pom.xml` 均不得注释）。
5. 内网手工改镜像后，改动要回写代码或登记到本表，避免源码与线上漂移。
6. 不要把未跟踪的个人目录（`.obsidian/`、`docs/nm-deliver/` 等）提交进仓库。
7. 当前不新建远端仓库；触发多人开发/交接时，从对应项目分支迁出到团队新仓并更新本表。

# hardware-schematic-review · 安装与装载

> 适用 agent：**Codex CLI** / **Claude Code**
> Skill 仓库：`git@192.168.2.101:haoxin.wang/skills.git`
> 分发产物：`hardware-schematic-review.zip`（解压后是一个 **干净** 的 `hardware-schematic-review/` 目录，里面就是 `SKILL.md` + `harness/` + `references/`）

skill 的装载约定是 **目录扫描**：

| Agent　　　　　　　　　　　　　　　　 | skill 安装位置　　　　　　　　　　　　　　 |
| ---------------------------------------| --------------------------------------------|
| Codex CLI　　　　　　　　　　　　　　 | `~/.codex/skills/<name>/SKILL.md`　　　　　|
| Claude Code（用户级，所有项目可用）　 | `~/.claude/skills/<name>/SKILL.md`　　　　 |
| Claude Code（项目级，仅当前项目可用） | `<project>/.claude/skills/<name>/SKILL.md` |

> 装好后**必须新开一个会话**，agent 才会扫到新 skill。当前会话装了用不了。

---

## 最简单版本

1. git clone 本仓库
2. 获得zip包的文件路径
3. 打开 codex / claude code，将文件路径发给LLM，告诉他，"请将这个zip安装在自己的skills, 安装好后汇报给我, 并告诉我如何使用"
4. 最后根据回复来使用

## 0. 前置条件

```bash
git --version          # 任何近版都行
unzip -v               # macOS / Linux 自带
codex --version        # 装了 Codex CLI 就有
claude --version       # 装了 Claude Code 就有

# 能 SSH 到 GitLab（首次连接会让你按 yes 确认指纹）
ssh -T git@192.168.2.101
```

如果 `ssh -T` 提示 `Permission denied (publickey)`，先在 GitLab 上把 `~/.ssh/id_*.pub` 加进去：**GitLab → 头像 → Edit profile → SSH Keys → Add new key**。

---

## 1. 从 GitLab 拿到 skill

两种方式，按场景选：

| 场景                       | 推荐方式               |
| ------------------------ | ------------------ |
| 只想装来用、不打算改 / 跟进更新        | **方式 A：只下 zip**    |
| 后续要 `git pull` 升级、或要参与维护 | **方式 B：git clone** |

### 方式 A · 只下 zip

```bash
mkdir -p ~/Downloads/skills && cd ~/Downloads/skills

# 用 git archive 从远端只取 zip 这一个文件（不下整个仓库历史）
git archive --remote=git@192.168.2.101:haoxin.wang/skills.git \
            --format=tar HEAD hardware-schematic-review.zip | tar -xv
```

如果 GitLab 没开 `git archive` 协议，退而求其次：

```bash
# 临时浅克隆，只取 zip，然后把仓库扔了
git clone --depth 1 git@192.168.2.101:haoxin.wang/skills.git /tmp/_skills
cp /tmp/_skills/hardware-schematic-review.zip ~/Downloads/skills/
rm -rf /tmp/_skills
```

或者直接在浏览器打开 `http://192.168.2.101/haoxin.wang/skills`，进 main 分支，对 `hardware-schematic-review.zip` 点 **Download**。

### 方式 B · git clone（推荐给会持续升级的人）

```bash
# 找个你管 skill 源代码的目录
mkdir -p ~/work/skills && cd ~/work/skills

git clone git@192.168.2.101:haoxin.wang/skills.git
cd skills
ls    # 应该看到 README.md / INSTALL.md / hardware-schematic-review.zip

# 以后升级
git pull
```

clone 出来的目录里**仍然是 zip 形式**（仓库就是这么打包的）。装到 agent 那里还是要走解压；clone 的好处是 `git pull` 一句就能拿到 zip 的新版。

---

## 2. 装到 Codex CLI

### 2.1 命令行版（推荐 · 最可控）

```bash
# 用方式 A 或 B 拿到的 zip 路径替换 ZIP=
ZIP=~/Downloads/skills/hardware-schematic-review.zip

mkdir -p ~/.codex/skills
unzip -o "$ZIP" -d ~/.codex/skills/

# 验证
ls ~/.codex/skills/hardware-schematic-review/SKILL.md
```

> 新版 zip 已经把 `__MACOSX` / `.DS_Store` 清掉了，所以不再需要解压后的额外清理。

### 2.2 让 Codex 自己装（懒人版）

打开 Codex CLI，把下面这段**直接发给它**（按你的 zip 实际路径改一下）：

```
我下了一个 skill 包，路径 ~/Downloads/skills/hardware-schematic-review.zip。
请你做三件事：
1) 把它解压到 ~/.codex/skills/，已存在同名目录就覆盖
2) ls 一下 ~/.codex/skills/hardware-schematic-review/SKILL.md 给我看结果
3) 提醒我新开一个会话才能用这个 skill
```

Codex 会用 shell 跑 `unzip` + `ls`，本质和 §2.1 一样，只是它替你打命令。**装完一定要 `exit` 当前会话、再启动一个新的 codex 会话**，新 skill 才会被加载。

### 2.3 如果你走的是 §1 方式 B（git clone）

可以把 clone 出来的 zip 解压一次就好；也可以走 **symlink 直挂** 模式（适合开发者，改源即生效）：

```bash
# 假设你 clone 在 ~/work/skills/skills/
cd /tmp && unzip -o ~/work/skills/skills/hardware-schematic-review.zip
# 把解压出来的目录软链到 ~/.codex/skills/
ln -sfn /tmp/hardware-schematic-review ~/.codex/skills/hardware-schematic-review
```

> 注意 `/tmp/` 在很多系统下会被定期清理，长期用请挪到 `~/work/skills-installed/` 之类的持久目录。

---

## 3. 装到 Claude Code

### 3.1 用户级 vs 项目级，怎么选？

| 场景                                    | 选哪个                                     |
| ------------------------------------- | --------------------------------------- |
| 你在多个不同项目里都想用这个 skill                  | **用户级** `~/.claude/skills/`             |
| skill 只服务某一个 repo（比如某硬件项目仓库），不想污染别的项目 | **项目级** `<project>/.claude/skills/`     |
| 想给团队同事一起用（随项目仓库走）                     | **项目级** + 把 `.claude/skills/` 提交到该 repo |

> 同一台机器、同一个 skill 同时存在用户级和项目级时，Claude Code 通常以**项目级优先**。

### 3.2 命令行版

**装到用户级：**

```bash
ZIP=~/Downloads/skills/hardware-schematic-review.zip

mkdir -p ~/.claude/skills
unzip -o "$ZIP" -d ~/.claude/skills/

ls ~/.claude/skills/hardware-schematic-review/SKILL.md
```

**装到项目级**（在某个项目根目录下执行）：

```bash
cd /path/to/your/project
ZIP=~/Downloads/skills/hardware-schematic-review.zip

mkdir -p .claude/skills
unzip -o "$ZIP" -d .claude/skills/

ls .claude/skills/hardware-schematic-review/SKILL.md
```

如果想让团队同事也用，把这一份提交进 repo：

```bash
git add .claude/skills/hardware-schematic-review
git commit -m "Vendor hardware-schematic-review skill"
```

### 3.3 让 Claude 自己装（懒人版）

打开 Claude Code，把下面这段直接发给它（按需替换路径 / 决定 scope）：

```
我下了一个 skill 包，路径 ~/Downloads/skills/hardware-schematic-review.zip。
请帮我装到 用户级 Claude 技能目录（~/.claude/skills/）：
1) mkdir -p ~/.claude/skills
2) unzip -o 上面那个 zip 到 ~/.claude/skills/，覆盖同名目录
3) ls ~/.claude/skills/hardware-schematic-review/SKILL.md 给我看
4) 提醒我需要新开一个 Claude Code 会话才会识别这个 skill
```

要装项目级，把上面的 `~/.claude/skills/` 换成 `.claude/skills/`（并先 `cd` 到那个项目根目录）即可。

---

## 4. 验证安装是否生效

**新开**一个 Codex / Claude Code 会话，发一句：

```
列出你当前能调用的所有 skills，找一下是否有 hardware-schematic-review，把它的 SKILL.md 第一段读给我看。
```

预期 agent 能：

1. 在 skill 列表里报告找到 `hardware-schematic-review`；
2. 读出 SKILL.md 顶部那段关于 Planner / Checker 角色路由的简介。

或者最朴素的方式：

```bash
# Codex
cat ~/.codex/skills/hardware-schematic-review/SKILL.md | head -20

# Claude Code 用户级
cat ~/.claude/skills/hardware-schematic-review/SKILL.md | head -20
```

能输出内容就表示**文件已就位**；agent 能不能"看见"再开会话验证。

---

## 5. 用起来

新会话里直接给 agent 你的原理图和网表：

```
我要做硬件原理图审核，请用 hardware-schematic-review 这个 skill。
原理图 PDF：/abs/path/to/board.pdf
网表 TXT  ：/abs/path/to/board_netlist.txt
按 Planner 的流程跑，最后把生成的 markdown 报告路径告诉我。
```

Agent（Planner 角色）会：

1. 读 SKILL.md → 走 planner_prompt.md；
2. 在你当前工作目录下建 `hardware_review/<YYYY-MM-DD-HH-MM-SS>/`；
3. 多轮 checkpoint → 聚合 tasks → 派 Checker 子 agent 并行审查；
4. 汇总后写 `schematic_review_report_<ts>.md` 到 work_dir 里，并把路径回给你。

详细流程见 `README.md`。

---

## 6. 升级 / 卸载

### 升级

**方式 A（zip 用户）：** 重下 zip → 重新 `unzip -o` 到同位置覆盖即可，agent 会读到新版（仍需新开会话）。

**方式 B（git clone 用户）：**

```bash
cd ~/work/skills/skills && git pull
# 然后重新解压到 ~/.codex/skills/ 或 ~/.claude/skills/，覆盖同名目录
```

### 卸载

```bash
# Codex
rm -rf ~/.codex/skills/hardware-schematic-review

# Claude Code 用户级
rm -rf ~/.claude/skills/hardware-schematic-review

# Claude Code 项目级
rm -rf <project>/.claude/skills/hardware-schematic-review
```

---

## 7. 常见问题

**Q1：装完了 agent 还说"没有这个 skill"。**
A：99% 是没新开会话。退出当前 codex / claude 进程，重新启动一个全新会话再试。

**Q2：`ssh -T git@192.168.2.101` 提示 Permission denied。**
A：SSH key 没上传到 GitLab。或者你的网络没通 192.168.2.101（VPN？）。

**Q3：`git archive --remote=...` 报 `fatal: operation not supported`。**
A：远端 GitLab 没开 archive 协议。改用方式 A 里的 fallback：`git clone --depth 1` 再 `cp` 出 zip。

**Q4：zip 里还看到 `__MACOSX/`？**
A：你拿的是旧版（commit `19507e1` 之前）。重新 `git pull` 或重下 zip 即可（commit `387b192` 起已清理）。

**Q5：用户级和项目级 Claude Code 装了两份会冲突吗？**
A：不冲突，项目级优先。但维护起来容易混，建议二选一。

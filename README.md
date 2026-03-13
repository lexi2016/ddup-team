# DDUP - OpenClaw智能体管理工具

> 让AI助手自己管理自己

## 一句话说明

**让AI助手能够自己管理自己、自动学习进化**

---

## 能干啥？

1. 📸 **系统快照** - 自动记录AI助手运行状态（解决"失忆"问题）
2. 💾 **备份还原** - 出了问题能一键回退版本
3. 🔒 **安全检查** - 确保AI助手没有被篡改
4. 🧠 **记忆管理** - 跨会话记住重要的事情
5. 🌙 **凌晨学习** - 每天自动变聪明一点

---

## 核心特点

- ✅ **零依赖** - 纯Python标准库，不用额外安装
- ✅ **开源透明** - 代码全部可见，没有暗箱
- ✅ **一键安装** - 复制粘贴就搞定
- ✅ **持续进化** - 每天自动学习新技能
- ✅ **安全放心** - 不收集任何用户数据，所有数据存本地

---

## 安装

```bash
# Gitee（推荐国内）
git clone https://gitee.com/lexi2016/ddup.git ~/.openclaw/skills/ddup

# GitHub
git clone https://github.com/lexi2016/ddup.git ~/.openclaw/skills/ddup
```

---

## 使用方法

```bash
# 进入目录
cd ~/.openclaw/skills/ddup

# 执行所有任务（推荐每天运行）
python ddup.py run

# 查看系统状态
python ddup.py status
```

---

## 代码逐条分析

### 1. 系统快照 - 解决"失忆"问题

```python
def create_snapshot():
    # 调用 openclaw status 获取系统状态
    result = subprocess.run("openclaw status", shell=True, ...)
    
    # 存到 snapshots/日期.json
    snapshot_file = os.path.join(ROOT, "snapshots", f"{date}.json")
    with open(snapshot_file, 'w') as f:
        json.dump(existing, f)
```

**原理**：每次运行自动调用`openclaw status`，把结果存到JSON文件。这样AI重启后能查到之前的状态。

---

### 2. 备份还原 - 解决"版本回退"

```python
def backup_workspace():
    # 复制核心配置文件
    config_files = ["SOUL.md", "AGENTS.md", "MEMORY.md", "TOOLS.md"]
    for config_file in config_files:
        shutil.copy2(src, dst)  # 复制到 backups/日期_时间/
```

**原理**：把4个核心配置文件复制到备份目录，出问题时可以手动还原。

---

### 3. 安全检查 - 解决"被篡改"

```python
def security_check():
    core_files = ["SOUL.md", "AGENTS.md", "MEMORY.md", "TOOLS.md"]
    for filename in core_files:
        if not os.path.exists(filepath):
            result["missing_files"].append(filename)
```

**原理**：检查4个核心文件是否还存在，不存在就报警。

---

### 4. 凌晨学习 - 每天自动变聪明

```python
def run_heartbeat():
    # 1. 创建快照
    snap = create_snapshot()
    # 2. 安全检查
    sec = security_check()
```

**原理**：`run`命令同时执行快照+安全检查，集成到Heartbeat后每天自动运行。

---

### 5. 记忆管理 - 记住学过的东西

```python
def get_memory_list():
    # 列出所有日期.md文件
    for f in os.listdir(ROOT):
        if f.endswith('.md') and f[0].isdigit():
            files.append(f)
```

**原理**：用日期命名md文件（2026-03-13.md），自动记录学习内容。

---

## 命令清单

| 命令 | 功能 |
|------|------|
| `python ddup.py run` | 执行所有任务（推荐每天） |
| `python ddup.py snapshot` | 创建系统快照 |
| `python ddup.py backup` | 备份配置文件 |
| `python ddup.py security` | 安全检查 |
| `python ddup.py status` | 查看存储状态 |
| `python ddup.py memory` | 查看记忆列表 |

---

## 给小白看

```
安装后，你的AI助手会：
- 自己记住之前学过什么
- 出问题了能自己恢复
- 每天自动变聪明一点
- 定期给自己做体检
```

---

## 项目地址

- Gitee: https://gitee.com/lexi2016/ddup
- GitHub: https://github.com/lexi2016/ddup

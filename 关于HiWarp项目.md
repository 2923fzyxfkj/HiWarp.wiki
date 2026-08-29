# 关于HiWarp项目
## 关于HiWarp项目的启发
* **HiWarp**项目是由[**HiWarp团队**]()自主制作的*Scratch脚本编辑器*
* **HiWarp**的起因是我们看**02Engine**等编辑器，我们也想要做一个自己的编辑器，所以就做了
## 关于HiWarp项目的设计理念
我们不仅开发了独属于自己的**功能**、**特效**，我们还借鉴了*优秀的编辑器*（***包括但不限于*****TurboWarp**、**02Engine**、**PenguinMod**、**Scratch**等编辑器）的**特点**（***包括但不限于*****扩展**、**功能**、**特效**等特点）
## 关于HiWarp项目的核心功能
* ***AI***
  - **AI 修改代码**
    - 输入**指令**调整**积木逻辑**，**优化程序**。
  - **AI 绘制角色**
    - **文字**生成**角色**、**背景素材**。
  - **免费DeepSeek-AI调用**
    - 我们**自研**的**技术**——可以让您**免费**用上**任何**官方**网页**、**软件**聊天**没有限制**的模型！
  - **自定义AI接口**
    - **自由**接入**各类大模型服务**。
* ***圆角绘图***
  - 绘制**柔和圆润**的**图形样式**。
* ***作品加密***
  - 通过**AES-128**、**AES-256**、**AES-512**等多种**对称密钥加密技术**来**保护**您的作品！我们支持**密码加密**和**密钥加密**。
## 关于HiWarp项目的信息
### [许可证](https://github.com/2923fzyxfkj/HiWarp?tab=MIT-1-ov-file)
* 使用了[MIT License](https://opensource.org/license/mit)
### [README](https://github.com/2923fzyxfkj/HiWarp/tree/master?tab=readme-ov-file)
### 制作者
* [主要开发者](https://github.com/2923fzyxfkj)
## 帮助我们一同开发HiWarp项目
### 帮我们修改代码！
#### PR要求
* PR 标题按 `<类型>(<范围>): <描述>` 格式写
  - `feat` 新功能
  - `fix` 修复 Bug
  - `docs` 文档
  - `refactor` 重构
  - `perf` 性能优化
  - `test` 测试
  - `chore` 构建/工具链
* PR 描述包含(可选做)
  - 变更类型（勾选）
  - 变更内容（做了什么）
  - 影响范围（改了什么模块/文件）
  - 测试情况（本地通过 / 新增测试）
  - 相关 Issue（Closes #xxx / Related #xxx）
  - 截图（如适用）
  - 额外说明（需要 Reviewer 注意的地方）
* 提交前自查
  - 代码风格符合项目规范
  - 所有测试通过
  - 无调试代码（`console.log`、`debugger` 等）
  - 已 rebase 或 merge 最新 main/master 分支
  - 提交信息使用规范格式
  - 已更新相关文档（README / Wiki）
  - 无敏感信息（API Key、密码等）
  - 已关联对应 Issue
* 一个 PR 只做一件事
  - 改动范围小，方便 Review
  - 方便回滚
* 描述要说明“为什么”，而不只是“做了什么”(可选做)
  - 提供上下文
  - 解释决策原因
* 有测试覆盖(可选做)
  - 新增功能有测试用例
  - Bug 修复有回归测试
* 响应 Review 反馈
  - 及时回复
  - 修改后重新请求 Review
* 合并方式
  - 优先 Squash and Merge（保持主分支历史干净）
  - 或 Rebase and Merge（保留提交历史）
#### PR流程

**1. 复刻（Fork）目标仓库**

在 GitHub 网页上，点击目标仓库右上角的 **Fork** 按钮，将仓库复制到自己的 GitHub 账户下。

**2. 将复刻仓库克隆到本地**

```bash
git clone https://github.com/你的用户名/目标仓库.git
cd 目标仓库
```

**3. 添加 upstream（方便同步原仓库更新）**

```bash
git remote add upstream https://github.com/原作者/目标仓库.git
```

验证：
```bash
git remote -v
```

**4. 创建功能分支**

```bash
git checkout main
git pull upstream main
git checkout -b feat/你的功能描述
```

分支命名规范：
- 新功能：`feat/添加登录`
- 修复 Bug：`fix/修复超时`
- 文档更新：`docs/更新README`

**5. 提交代码变更**

```bash
git status
git add .
git commit -m "feat: 添加自动登录功能"
```

提交信息规范：
- `feat: 添加新功能`
- `fix: 修复某个 Bug`
- `docs: 更新文档`
- `refactor: 重构某模块`
- `perf: 优化性能`
- `test: 添加测试`
- `chore: 更新依赖`

**6. 推送分支到远程复刻仓库**

```bash
git push origin feat/你的功能描述
```

第一次推送：
```bash
git push --set-upstream origin feat/你的功能描述
```

**7. 在 GitHub 上发起 Pull Request**

1. 打开你的复刻仓库页面
2. 点击 **Contribute** → **Open Pull Request**
3. 确认 base repository、base、head repository、compare
4. 点击 **Create Pull Request**

**8. 填写 PR 描述**

```markdown
## 变更内容
- 添加了自动登录功能

## 测试情况
- 本地测试通过

## 相关 Issue
Closes #123
```

**9. 同步原仓库更新**

```bash
git fetch upstream
git checkout feat/你的功能描述
git merge upstream/main
git push origin feat/你的功能描述
```

**10. 响应 Review 反馈**

```bash
git add .
git commit -m "fix: 根据 Review 意见修改"
git push origin feat/你的功能描述
```

**11. 合并**

推荐 **Squash and Merge**。

**12. 删除功能分支**

```bash
git branch -d feat/你的功能描述
git push origin --delete feat/你的功能描述
```
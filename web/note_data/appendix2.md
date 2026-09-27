# 附录 2：Git Bash 与 GitHub 常用指令

> 本附录依据之前生成的《Git Bash 与 GitHub 常见操作指南（完整版）》重新整理。重点不是背命令，而是形成一套安全的使用顺序：**先确认目录 → 再确认仓库 → 再确认远程 → 再确认提交 → 最后 push**。

## 1. 每次打开 Git Bash 先检查什么

在执行 `git init`、`git add .`、`git push` 之前，先确认自己到底在哪个目录、这个目录是不是正确的 Git 仓库。

```bash
pwd
ls -la
git status
```

如果提示符只有 `~`，通常表示还在用户主目录，不要直接在这里执行 `git init` 或 `git add .`。

路径中含中文或空格时，建议使用英文半角双引号：

```bash
cd "/c/Users/LENOVO/Desktop/项目名称"
```

确认当前 Git 仓库根目录：

```bash
git rev-parse --show-toplevel
git rev-parse --is-inside-work-tree
```

命令卡住、误粘贴或想取消当前命令时：

```text
Ctrl + C
```

## 2. Git 的四个区域

| 区域 | 典型命令 | 作用 |
|---|---|---|
| 工作区 | 直接编辑文件 | 电脑中实际看到的项目文件 |
| 暂存区 | `git add` | 选择哪些变化进入下一次提交 |
| 本地仓库 | `git commit` | 在本机保存可追溯版本 |
| 远程仓库 | `git push` | 把本地提交上传到 GitHub |

最基本的上传方向：

```bash
git status
git diff
git add .
git diff --staged
git commit -m "说明本次修改"
git push
```

**注意：** `git add` 和 `git commit` 都不会把内容上传到 GitHub，真正改变远程仓库的是 `git push`。

最基本的下载方向：

```bash
git fetch origin
git pull --rebase origin main
```

`git fetch` 主要获取远程提交和分支信息，不直接修改当前工作区；`git pull` 会进一步把远程更新整合到当前分支。

## 3. 第一次上传项目

### 3.1 上传到真正的空仓库

```bash
cd "/c/项目路径"
git init
git status
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main
```

适用条件：GitHub 远程仓库中没有提前创建 README、LICENSE 或 `.gitignore`。

### 3.2 远程仓库已经有 README，并且需要保留

```bash
git remote add origin https://github.com/用户名/仓库名.git
git fetch origin
git pull --no-rebase origin main --allow-unrelated-histories
# 手工解决冲突后
git add .
git commit -m "合并本地项目与远程初始化内容"
git push -u origin main
```

如果文件中出现下面这些标记，说明发生冲突：

```text
<<<<<<<
=======
>>>>>>>
```

必须保留正确内容并删除冲突标记，再继续提交。

### 3.3 `src refspec main does not match any`

通常表示本地还没有成功提交，或者当前分支并不是 `main`：

```bash
git status
git branch
git log --oneline
git add .
git commit -m "Initial commit"
git branch -M main
```

## 4. 日常更新、新电脑与多设备同步

### 4.1 日常修改后上传

```bash
git status
git diff
git add .
git diff --staged
git commit -m "说明本次修改"
git pull --rebase origin main
git push
```

### 4.2 新电脑或新目录继续维护

```bash
git clone https://github.com/用户名/仓库名.git
cd 仓库名
git status
git remote -v
```

### 4.3 本地有未完成修改，但需要先同步远程

```bash
git stash push -u -m "临时保存"
git pull --rebase origin main
git stash pop
```

常用 stash 指令：

```bash
git stash
git stash list
git stash show -p stash@{0}
git stash apply
git stash pop
git stash drop stash@{0}
```

## 5. 远程仓库与 `origin`

查看远程仓库：

```bash
git remote
git remote -v
git remote get-url origin
git remote show origin
```

第一次添加远程：

```bash
git remote add origin https://github.com/用户名/仓库名.git
```

如果出现 `remote origin already exists`，不要再 `add`，而是修改地址：

```bash
git remote set-url origin https://github.com/用户名/正确仓库.git
```

删除本地的远程配置：

```bash
git remote remove origin
```

它只删除本地配置，不会删除 GitHub 上的仓库。

## 6. 分支的常用操作

```bash
git branch
git branch -a
git switch 分支名
git switch -c 新分支
git merge 分支名
git branch -d 分支名
git branch -D 分支名
```

把当前分支改名为 `main`：

```bash
git branch -M main
```

推送指定分支：

```bash
git push origin 分支名
```

删除远程分支：

```bash
git push origin --delete 分支名
```

`git branch -D` 和删除远程分支都属于高风险操作，执行前先确认提交已经合并或另有备份。

## 7. 合并与 rebase 冲突

冲突发生后先看：

```bash
git status
```

处理步骤：

1. 打开冲突文件；
2. 保留正确内容并删除 `<<<<<<<`、`=======`、`>>>>>>>`；
3. 执行 `git add 冲突文件`；
4. merge 流程执行 `git commit`，rebase 流程执行 `git rebase --continue`。

放弃当前 merge：

```bash
git merge --abort
```

放弃当前 rebase：

```bash
git rebase --abort
```

## 8. 撤销与恢复

### 8.1 未提交修改

丢弃某个文件的未暂存修改：

```bash
git restore 文件名
```

取消暂存，但保留文件修改：

```bash
git restore --staged 文件名
git restore --staged .
```

### 8.2 已经提交

公共仓库中已经推送的提交，通常优先使用：

```bash
git revert 提交号
```

`revert` 会生成一个“反向提交”，不会直接删除历史。

重做本地提交时可能用到：

```bash
git reset --soft 提交号
git reset --mixed 提交号
git reset --hard 提交号
```

其中 `git reset --hard` 会同时改变分支、暂存区和工作区，可能直接丢失修改，属于极高风险命令。

找回误 `reset`、误操作前的提交：

```bash
git reflog --all
git branch rescue 提交号
git cherry-pick 提交号
```

## 9. `.gitignore`、缓存文件与大文件

查看哪些文件已经被 Git 跟踪：

```bash
git ls-files
```

检查某个文件为什么被忽略：

```bash
git check-ignore -v 文件名
```

已经跟踪的文件，即使后来加入 `.gitignore` 也不会自动停止跟踪。可执行：

```bash
git rm --cached 文件名
git rm -r --cached 目录
```

如果整个忽略规则发生较大变化，可以重新应用索引：

```bash
git rm -r --cached .
git add .
git status
```

这一步影响范围很大，重新 `add` 后一定要检查 `git status`。

查找超过 50 MiB 的文件：

```bash
find . -type f -size +50M -print
```

Git LFS 常用命令：

```bash
git lfs install
git lfs track "*.nnue"
git lfs ls-files
```

## 10. 网络与连接诊断

先判断 GitHub 网页 HTTPS 是否可达：

```bash
curl -I https://github.com
```

再测试 Git 远程接口：

```bash
git ls-remote origin
```

查看代理来源：

```bash
git config --show-origin --get-regexp proxy
```

输出 HTTPS 详细日志：

```bash
GIT_CURL_VERBOSE=1 git ls-remote origin
```

输出 Git 执行跟踪：

```bash
GIT_TRACE=1 git push
```

常见网络报错如 `Failed to connect to github.com port 443`、`Connection was reset`、`curl 28`，应先让 `git ls-remote origin` 正常工作，再继续排查 push。

## 11. 标签与发布

查看标签：

```bash
git tag
```

创建带说明的标签：

```bash
git tag -a v1.0 -m "Release v1.0"
```

查看标签：

```bash
git show v1.0
```

推送标签：

```bash
git push origin v1.0
git push --tags origin
```

删除本地标签：

```bash
git tag -d v1.0
```

删除远程标签：

```bash
git push origin :refs/tags/v1.0
```

导出一个不包含 `.git` 历史的干净源码 ZIP：

```bash
git archive --format=zip --output=project.zip HEAD
```

## 12. 查看状态、历史与差异

```bash
git status
git status --short
git diff
git diff --staged
git diff HEAD~1 HEAD
git log
git log --oneline
git log --oneline --graph --all --decorate
git show 提交号
git rev-parse HEAD
git reflog --all
```

提交前至少看一次 `git status` 和 `git diff --staged`，可以避免把不该提交的文件一起提交。

## 13. 常见报错速查

| 报错关键词 | 常见原因 | 推荐处理 |
|---|---|---|
| `No such file or directory` | `cd` 没进入目标目录 | 检查路径，路径含空格时加英文双引号 |
| `fatal: not a git repository` | 当前目录及上级没有 `.git` | 进入正确目录；只有项目从未初始化时才 `git init` |
| `remote origin already exists` | `origin` 已经存在 | `git remote set-url origin 正确地址` |
| `Repository not found` | 仓库不存在或账号无权限 | 修正 URL，确认账号与权限 |
| `src refspec main does not match any` | 没有可推送的 `main` 提交 | 先成功 `commit`，再确认分支名 |
| `nothing to commit, working tree clean` | 没有新修改需要提交 | 通常是正常状态 |
| `fetch first` | 远程存在本地没有的提交 | 通常先 `pull`；确认覆盖时才考虑强推 |
| `non-fast-forward` | 本地落后或历史分叉 | 通常 `git pull --rebase` |
| `refusing to merge unrelated histories` | 本地与远程没有共同祖先 | `--allow-unrelated-histories`，并准备处理冲突 |
| `CONFLICT` | merge/rebase 冲突 | 手工解决冲突后 `git add` 再继续 |
| `GH001: Large files detected` | 历史中含超大文件 | 从历史移除，或改用 LFS/Release |
| `Failed to connect ... 443` | 无法建立 HTTPS 连接 | 先排查 `git ls-remote` |
| `Authentication failed` | 身份验证失败 | 重新完成浏览器验证或更新凭据 |
| `current branch has no upstream branch` | 当前分支未关联远程 | `git push -u origin main` |
| `Everything up-to-date` | Git 判断没有新引用可推送 | 结合 SHA 和前面的报错判断，不要只看这一行 |
| `index.lock exists` | 上次 Git 进程异常或另一个 Git 正在运行 | 确认无 Git 进程后再处理锁文件 |

## 14. 高风险命令

| 命令 | 风险 | 主要后果 |
|---|---|---|
| `rm -rf 文件夹` | 极高 | 直接递归删除目录，通常不进回收站 |
| `git reset --hard` | 极高 | 覆盖工作区、暂存区并移动分支 |
| `git clean -fd` | 极高 | 删除未跟踪文件和目录 |
| `git push --force` | 极高 | 无条件改写远程历史 |
| `git push --force-with-lease` | 高 | 仍会改写远程历史，但会先检查远程变化 |
| `git branch -D` | 高 | 强制删除可能未合并的分支 |
| `git rm -r --cached .` | 高 | 重建整个索引，必须重新 `add` 并复查 |

强制推送前至少执行：

```bash
pwd
git status
git fetch origin
git log --oneline --graph --all -20
git remote -v
git branch backup-before-force origin/main
```

如果不能明确说出“哪些提交会被覆盖、原提交在哪里备份”，就不要执行强制推送。

## 15. 常用命令速查表

| 类别 | 命令 | 作用 |
|---|---|---|
| Bash | `pwd` | 显示当前目录完整路径 |
| Bash | `ls -la` | 显示普通文件与隐藏文件 |
| Bash | `cd "路径"` | 切换目录 |
| Bash | `mkdir 文件夹` | 创建目录 |
| Bash | `cp -r 源 目标` | 递归复制目录 |
| Bash | `mv 旧名 新名` | 移动或重命名 |
| Git | `git --version` | 查看 Git 版本 |
| Git | `git init` | 初始化本地仓库 |
| Git | `git clone 地址` | 克隆远程仓库 |
| Git | `git status` | 查看当前状态 |
| Git | `git diff` | 查看未暂存修改 |
| Git | `git diff --staged` | 查看已暂存修改 |
| Git | `git add .` | 暂存当前目录全部变化 |
| Git | `git add 文件名` | 暂存指定文件 |
| Git | `git commit -m "说明"` | 创建本地提交 |
| Git | `git log --oneline` | 简洁查看提交历史 |
| Git | `git remote -v` | 查看远程地址 |
| Git | `git fetch origin` | 获取远程信息，不直接修改工作区 |
| Git | `git pull --rebase origin main` | 拉取并以 rebase 方式整合 |
| Git | `git push -u origin main` | 首次推送并建立跟踪 |
| Git | `git push` | 日常推送 |
| Git | `git switch -c 新分支` | 创建并切换分支 |
| Git | `git merge 分支名` | 合并指定分支 |
| Git | `git restore 文件名` | 丢弃未暂存修改 |
| Git | `git restore --staged 文件名` | 取消暂存 |
| Git | `git revert 提交号` | 用新提交撤销旧提交 |
| Git | `git reflog --all` | 查看本地引用移动记录 |
| Git | `git stash` | 临时保存修改 |
| Git | `git tag -a v1.0 -m "说明"` | 创建带说明的标签 |
| Git | `git archive ...` | 导出不含 `.git` 的源码压缩包 |

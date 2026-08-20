#学习记录
只是我学习Git学习项目
第二步：提交这个文件到 main 分支
1.按 Ctrl+Shift+G 打开"源代码管理"面板
2.你会看到 README.md 在"更改"列表中
3.鼠标悬停在 README.md 上 → 点击右侧的 "+" 号（暂存）
4.在顶部的输入框中输入提交信息：Initial commit
5.点击提交按钮（对号图标）或按 Ctrl+Enter
第三步 点击VScode 左下角的master，在弹出的列表顶部选择Create new branch，输入分支名 ，按回车，创建出新的分支
第四步
打开浏览器，登录 GitHub
点击右上角的 "+" → "New repository"
Repository name 填：学习记录（或者你喜欢的英文名，比如 learning-git）
不要勾选 "Add a README file"（因为本地已经有 README 了）
点击 "Create repository"
你会看到一个页面，上面有一段类似这样的地址：
text
https://github.com/你的用户名/学习记录.git
回到 VS Code 终端，输入：git remote add origin https://github.com/你的用户名/学习记录.git
推送代码到远程 git push -u origin feature-first
第五步  把 feature-first 分支合并到 master 分支
方法 A：通过左下角分支菜单（推荐）
再次点击 VS Code 左下角的 master
在弹出的列表中选择 "Merge Branch..."（合并分支）
输入或选择 feature-first
按回车，VS Code 会自动执行合并
方法 B：通过命令面板
按 Ctrl+Shift+P 打开命令面板
输入 Git: Merge Branch 并选择
选择 feature-first
方法 C：在终端里用命令
bash
git merge feature-first
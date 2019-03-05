Git init 初始化git
Git diff file.txt 查看修改过的内容
Git status 查看文件的当前状态
Git log 查看历史记录
Git reset --hard HEAD^ 版本回退
Git reset --hard 1094a  commondid
Git reflog 查找commond id
Git checkout -- readme,txt回退到之前的状态
Git push -u origin master推送并关联
Git push origin master
Git clone XXXXX
查看分支：git branch
创建分支：git branch <name>
切换分支：git checkout <name>
创建+切换分支：git checkout -b <name>
合并某分支到当前分支：git merge <name>
删除分支：git branch -d <name>
强行删除分支：git branch -D <name>
Git status
Git commit -m "reason"
Git merge --no-ff -m "reasons"  dev   非快速分支
Git stash 储藏
Git stash list显示储藏列表
Git stash pop 恢复储藏的同时删除list中相应的项目
Git stash drop删除储藏
Git stash apply恢复储藏
Git stash apply <stash@{n}>恢复特定的第n个储藏
Git remote 查看远程信息
Git remote -v查看详细远程信息
Git push origin master推送分支
Git pull拉取
Git  clone XXXXX 克隆
Git checkout -b dev origin/dev在远端创建分支
Git branch --set-upstream-to=origin/dev dev将远程分支和本地分支关联起来
Rebase 将交叉的线变成直线
Git tag <tagname>
Git show <tagname>
Diff --git a/readme.txt b/readme.txt
Git tag -a <tagname> -m "balabala"
Git tag -d <tagname>
Git push origin <tagname>
Git push origin --tags
命令git push origin :refs/tags/<tagname>可以删除一个远程标签先从本地删除，再从远端删除
Git clone git@github.comXXX
Fork
Git remote 
Git remote -v
Git remote rm origin
Git remote add github git@githubXXXX

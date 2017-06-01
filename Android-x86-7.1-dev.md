# Android-x86-7.1代码开发说明
Android-x86-7.1 的开发分支为**multiwindow-nougat**

1. 首先启动docker
```
docker start -ai  ${name}-7.1 #例如 docker start -ai xxx-7.1
```
外部目录~/OTO7.1/${name}映射至docker内目录/root/${name}，例如~/OTO7.1/xxx --> /root/xxx <br>
故源码的下载和编译请在/root/${name}目录中进行。

2. 下载repo工具，建立工作目录

```
mkdir ~/bin
PATH=~/bin:$PATH
curl http://192.168.0.185/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo

mkdir WORKING_DIRECTORY
cd WORKING_DIRECTORY
```
3. 初始化仓库, 并选择multiwindow-nougat版本:
```
repo init -u git://192.168.0.185/nougat-x86/manifest.git -b multiwindow-nougat  
#如果提示无法连接到 gerrit.googlesource.com，可以编辑 ~/bin/repo，把 REPO_URL 一行替换成：REPO_URL = 'git://192.168.0.185/git-repo'
```

4. 同步源码树（以后只需执行这条命令来同步）：
```
repo sync
```

5. 建立multiwindow-nougat开发分支，设置代码提交的远程仓库别名为“devorg”
```
repo start multiwindow-nougat --all 

repo forall -c 'git remote add devorg git://192.168.0.185/nougat-x86/$REPO_PROJECT.git $@'
```

---
PS：
上述步骤在首次操作完成后，便可开始代码开发：
在对某个project的代码进行更改前，请确保当前是multiwindow-nougat分支；
单个project提交，在该project目录下：
```
git commit -a -m "xxx commit info"
git push devorg multiwindow-nougat:refs/heads/multiwindow-nougat 
```

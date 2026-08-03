# git实践
## 仓库初始化
`git init`
![alt text](start.png)
## 查看
`ls`
![alt text](93bad99a8ed99271cdaa95b0087ae7b9.png)
## 将所有文件放入暂存区
`git add .`
![alt text](image.png)
## 查看暂存区的内容
`git ls-files`
![alt text](image-1.png)
## 将文件从暂存区中拿出
`git reset`
![alt text](image-2.png)
## 提交到本地仓库
git commit -m "初次提交：学习报告，机器学习知识点，git实践"
![alt text](6e31e600516c4a2fbc6f4c7d71d6c3a5.png)
## 确保所有修改都已提交
`git status`
![alt text](62c3deaf24d458d37f74cf64d247c312.png)
## 放弃修改
文件被改动了，但是没有放入暂存区，无法提交，放弃修改
`git restore git/git.md`
![alt text](dc7d1afc9a8df8b4c85132e1f9950dce.png)
## 本地仓库绑定远程仓库地址
`git remote add origin https://github.com/shim1226/machine-learning`
![alt text](eddec29ababd9d4088925335b6512404.png)
## 上传到远程仓库
`git push origin main`
![alt text](b7427572748efe64a33600e40d7cc453.png)
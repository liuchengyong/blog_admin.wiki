
    git checkout develop
1 创建工作分支  
    git checkout develop   
    git pull origin develop   
    git checkout -b dev/name/work

- 提交测试
     git checkout qa/version  
     git merge dev/name/work  
	git push origin qa/version  

- 提交生产  
	git checkout qa/version  
	git merge dev/name/work  
	git push origin qa/version

先切换到develop分支，
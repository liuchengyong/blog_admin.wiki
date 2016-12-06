- master分支  
将master分支作为发布分支，该分支上的代码永远处于发布状态。master的每个commit均应该打有发布版本tag。   

- hotfix分支  
用于修补发布后版本的bug。命名方式：hotfix/发布版本号/bugID或名称，发现发布版本bug后，从master分支branch off，进行bug修复，完成后cherry pick回develop分支，并生成新的master commit后发布。

- develop分支   
始终反映最新开发进展，程序员的日常工作分支。持续集成工具在develop分支上定时进行nightly build并进行回归测试。
develop: 为即将合并到master上
dev/name/work: 为工作分支，是以develop为基础的工作分支。

- qa/*
测试分支，该分支上的代码永远处于测试状态，来源于开发分支dev/name/work

- conflict/qa/
来源于qa，目的时测试冲突解决分支
# 疑難雜症
* 上傳已更動過檔案的幾個步驟：<br\>
`git add .`<br\>
`git checkout`<br\>
`git commit`<br\>
`git push`<br\>
[<參考資料>如何提交git](http://coding.memory-forest.com/%E5%A6%82%E4%BD%95%E7%94%A8git-%E5%B0%87%E5%8E%9F%E5%A7%8B%E7%A2%BC%E4%B8%8A%E5%82%B3%E8%87%B3-github.html)<br\>

* 常用的指令<br\>
git push [remote] 把檔案push到remote repository的branch，一般來說都是 git push origin master<br\>
git config --list 查看自己的設定值。<br\>
git status 查看目前這個repo的檔案狀態。<br\>
git config --global core.editor [***] 指定編輯器為***<br\>
git rm -f [filename] 移除filename的暫存，並把它刪除<br\>
git rm --cached [filename] 移除filename的暫存，成為未追蹤，但不刪除。<br\>
git mv a b = mv a b + git rm a + git add b<br\>
git log 看以前的log<br\>
git checkout [filename] 復原己修改的filename<br\>
git commit --amend 更動最後一次提交<br\>
git reset head [filename] 取消被暫存的filename<br\>
git remote show [remote] 查看remote repository的狀況<br\>
git config --global alias.[short] [command] 將command alias 為short<br\>
git branch [branchname] 新增一個為branchname 的branch<br\>
git checkout [branchname] 將HEAD移到branchname的branch<br\>
git branch -d [branchname] 刪除branchname<br\>
[<參考資料>[資工雜筆] 初用git和github——一些簡單指令的筆記]https://noootown.wordpress.com/2015/06/19/git-first-use/<br\>
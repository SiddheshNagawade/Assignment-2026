# git exercises writeups

1. master
- ran `bash configure.sh` to setup git start and git verify commands
- `git start master` created a commit automatically
- ran git verify to submit

2. commit-one-file
- two files A.txt and B.txt were present
- used git add on only A.txt to stage one file
- committed and verified

3. commit-one-file-staged
- Both files were already staged
- used `git restore --staged B.txt` to unstage B.txt
- then committed only A.txt

4. ignore-them
- created a .gitignore file with rules for *.exe, *.o, *.jar and libraries/
- committed the .gitignore file

5. chase-branch
- chase-branch was behind escaped branch by two commits
- ran git fetch first to download the branch
- then git merge escaped to bring it to the same commit

6. merge-conflict
- ran git merge another-piece-of-work which caused a conflict in equation.txt
- opened the file, saw <<<<<<< and >>>>>>> markers
- both sides were parts of the same equation so wrote `2 + 3 = 5`
- staged and committed to complete the merge

7. save-your-work
- ran `git stash` to save unfinished work on the side
- removed the bug line from bug.txt and committed
- ran git stash pop to get the work back
- added "Finally, finished it!" to bug.txt
- committed both bug.txt and program.txt

8. change-branch-history
- needed my branch to start after hot-bugfix instead of before it
- `git rebase hot-bugfix` replayed my commits on top of it

9. remove-ignored
- ignored.txt was still tracked even though it was in .gitignore
- because it was added before the rule existed
- `git rm --cached ignored.txt` stopped tracking without deleting the file

10. case-sensitive-filename
- needed to rename File.txt to file.txt
- regular mv doesn't work on mac since filesystem is case insensitive
- `git mv File.txt file.txt` made git recognise the rename properly

11. fix-typo
- file.txt had wordl instead of world
- Fixed the file and used `git commit --amend` to rewrite the last commit
- kept the message as "Add Hello world"

12. forge-date
- used git commit --amend with --date flag to change the commit timestamp to 1987

13. fix-old-typo
- typo was in an older commit, not the latest one so amend wasn't enough
- used `git rebase -i HEAD~2` to go back to that commit
- marked it as edit, fixed the typo, amended with correct message
- ran git rebase --continue but got a conflict since both commits touched same file
- resolved conflict manually, kept both lines with correct spelling
- ran git rebase --continue again to finish

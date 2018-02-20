
1) !!!**Very important**!!! Before doing anything, get the changes on the remote repo using `git pull`.

1) Make the necessary change for **1 issue** in your local repo.

2) Add the changes with the command `git add file1 file2 … filex`.

3) Commit the changes and include the issue number in the commit with `git commit -m “fixes #issueNumber”` where 'issueNumber' is replaced with the actual issue number. See more at
[here](https://stackoverflow.com/questions/1687262/link-to-the-issue-number-on-github-within-a-commit-message).

4) Push changes to remote repo with `git push`.

5) Go to the issue on Github and add a comment including the commit where it was fixed. To include the commit where the issue was fixed:  
     i. Go to https://github.com/nathanaelandrews/sp.scRNAseqAnalysis/commits/master  
     ii. Find the commit  
     iii. Copy the SHA, the left button on the right side of the commit. When you put your cursor over it it says ‘Copy the full SHA’  
     iv. Paste it into the issue comment. 

6) Close the issue.
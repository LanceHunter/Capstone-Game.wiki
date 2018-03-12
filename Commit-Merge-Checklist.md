`Branch diagram:`  
`  `  
`Master`  
`|`  
`v`  
`Dev---->Staging---->Deploy`  
`^`  
`|`  
`|`  
`|-->Feature`  
`......^`  
`......|`  
`......v`  
`.....You`  

### Committing to your personal branch:

* Do it all the time. Go nuts.
* Be sure to push every commit.

### Merging **from** feature branch **to** your personal branch

* Do this at the beginning of the day, or any time someone working from the same feature branch reports a big breakthrough/change in your feature branch's code.
* `git checkout (feature branch)`, then `git pull`, then `git checkout (your branch)`, `git merge (feature branch)`, finally, `git push`
* NOTE: You are responsible for handling any merge conflicts. (If presented with a choice between code from the feature branch and code from your branch, try to select from feature branch unless you know that code is wrong/outdated.)

### Merging **from** your personal branch **to** your feature branch

* **First**, run any tests for your feature. Make sure they pass (if they aren't passing and you think it's the test's fault, consult the test-writer to double-check).
* Talk to the Merge-Master. He'll make sure no one else is trying to merge to the same branch at the same time.
* Once you get the go-ahead from the Merge-Master, merge the branch

### Merging **from** a feature branch **to** the Dev branch

* Run any tests for that feature. Make sure they pass.
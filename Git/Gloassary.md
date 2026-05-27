

## Terminology 
- HEAD: The commit you have checked out.
- Index: The contents of the stage files, meaning what the next commit would contain.
- Working tree: All the files inside the repository locally on the computer.
- Commit refference: This can be the commit hash, or short hash, and also it can be a tag, or HEAD

 

|Mode|HEAD|Index|Working tree|
|---|---|---|---|
|`--soft`|reset|unchanged|unchanged|
|`--mixed`|reset|reset|unchanged|
|`--hard`|reset|reset|reset|


git常用命令速查表

- 与远程仓库相关的命令
    - `git clone git@github.com:USER-NAME/REPOSITORY-NAME.git`
    - `pit push` 或 `git push origin main`

- 与工作流程相关的命令
    - `git add .`
    - `git commit -m "A message describing what you have done to make this snapshot different"`

- 与检查状态或日志历史相关的命令
    - `git status`
    - `git log`

基本的 Git 语法是 `program | action | destination`

例如：
- `git add .`被解读为`git | add | .`，其中句点代表当前工作目录中的所有内容
- `git commit -m "message"`被解读为`git | commit -m | "message"`
- `git status`被解读为`git | status | (no destination)`

## Git Client
Console **AND** [SourceTree](http://www.sourcetreeapp.com/) (or any GUI you feel comfortable)  
The reason I choose SourceTree:
- Free (Registration still required, I think it's just a process for keeping track of users)
- Clarity, for reading current repo status, commit tree and differences between commits
- Integration with git-flow (talk later)

Sure you still need console sometimes for development using git or force push (rarely)

## Git Flow
[Here is the article](http://nvie.com/posts/a-successful-git-branching-model/)  
For short it is a tool for applying the branching model to keep branches clearer

The spirit is to name branches under *folders*  
Like `feature/mail/weekly-summary` or `upgrade/rails4`


## Commit Style (completely personal opinion)
Add these symbols with a space to the beginning of each line in commit message  
This should (again just "I think") make the log easier to read
- `+` for Addition
- `-` for Removal
- `*` for changes (feature or behaviour only, not code change)
- `!` for bug fixes
- `^` for external dependency update (For Rails it's gems most of the time, and JS plugins sometimes)
- `$` for refactor
- `~` for comment/style/whitespaces change only

## Version Control Simulation Reflection by Mia Young

## Creating and Managing Branches

I started by making an initial commit on main so the project had a starting point to branch from. Before building any features, I created a review/main branch at that starting point. This gave my pull request a fixed "before" version to compare my finished work against. I then created feature/header with git checkout -b, built a basic index.html with a header, and committed it. After switching back to main, I saw that the header was not there, which showed me that each branch keeps its own version of the project. I created a second branch, feature/footer, from main and added a footer. Working this way let each feature develop on its own without affecting the official version of the project. I also added a .gitignore file to keep macOS system files out of the repository.

## Handling the Merge Conflict

To simulate a conflict, I went back to feature/header and added a different footer, so both branches had changed the same part of the file. Merging feature/footer into main worked as a fast-forward, but merging feature/header afterward stopped with a conflict. I opened index.html, read the conflict markers to see which version came from each branch, and combined them into one clean page with a single header and footer. I removed the markers, staged the file, and committed the merge. Running git status confirmed that the conflict was fully resolved.

## How Pull Requests Support Quality and Collaboration

Opening a pull request from main into review/main showed every change in one place, which made it easy to check my own work before anyone else saw it. The description explained what I changed and why. Reviewing a classmate's pull request showed me how comments and approvals catch mistakes early and keep a team in agreement on what gets merged. Pull requests turn individual work into a shared, reviewable process.

## Challenges and Solutions

My first push failed because my local repository used the SHA-256 hash format while GitHub expected SHA-1. I fixed this by setting SHA-1 as my default with `git config --global init.defaultObjectFormat sha1` and recreating the repository, then deleting the old one. I also learned to check my terminal prompt before running commands, after accidentally running Git in my home folder and later in a folder that had been moved to the Trash. Using `pwd` and `ls -a` helped me confirm where I was. Finally, my first commit was labeled "Added header section" even though it only contained an empty file, and one other message was very vague. Next time I will write messages that describe exactly what each commit contains as I go.

## Key Takeaways

Branches let me build features in isolation and merge them only when they are ready. Merge conflicts are not errors; they are Git asking me to make a decision. Clear commit messages and pull request descriptions make my work easier for teammates to understand and review.
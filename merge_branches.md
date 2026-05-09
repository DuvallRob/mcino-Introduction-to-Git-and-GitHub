theia@theia-duvallrobert:/home/project$ curl -s https://api.github.com/repos/DuvallRob/mcino-I
ntroduction-to-Git-and-GitHub | jq -r '.parent.
clone_url'
https://github.com/ibm-developer-skills-network/mcino-Introduction-to-Git-and-GitHub.git
theia@theia-duvallrobert:/home/project$ git clong https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git
git: 'clong' is not a git command. See 'git --help'.

The most similar command is
        clone
theia@theia-duvallrobert:/home/project$ git clone https://github.com/DuvallRob/mcino-Introduct
ion-to-Git-and-GitHub.git
Cloning into 'mcino-Introduction-to-Git-and-GitHub'...
remote: Enumerating objects: 35, done.
remote: Total 35 (delta 0), reused 0 (delta 0), pack-reused 35 (from 1)
Receiving objects: 100% (35/35), 17.46 KiB | 17.46 MiB/s, done.
Resolving deltas: 100% (6/6), done.
theia@theia-duvallrobert:/home/project$ cd mcino-Introduction-to-Git-and-GitHub
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git checkout -b bug-fix-typo
Switched to a new branch 'bug-fix-typo'
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git add README.md
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git commit -m "Fixed typo in README"
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'theia@theia-duvallrobert.(none)')
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git config --global user.name "Duvall Roberts"
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git commit -m "F-
m "Fixed typo in README"
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'theia@theia-duvallrobert.(none)')
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git config --global user.email "duvallroberts@gmail.com"
  git config --global user.name "Duvall Roberts"
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git commit -m "Fixed typo in README"
[bug-fix-typo f74edf6] Fixed typo in README
 1 file changed, 1 insertion(+), 1 deletion(-)
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': DuvallRob
Password for 'https://DuvallRob@github.com': 
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git/'
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': DuvallRob
Password for 'https://DuvallRob@github.com': 
remote: Permission to DuvallRob/mcino-Introduction-to-Git-and-GitHub.git denied to DuvallRob.
fatal: unable to access 'https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git/': The requested URL returned error: 403
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': DuvallRob
Password for 'https://DuvallRob@github.com': 
remote: Permission to DuvallRob/mcino-Introduction-to-Git-and-GitHub.git denied to DuvallRob.
fatal: unable to access 'https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git/': The requested URL returned error: 403
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ rm ~/.git-credentials
rm: cannot remove '/home/theia/.git-credentials': No such file or directory
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': DuvallRob
Password for 'https://DuvallRob@github.com': 
remote: Permission to DuvallRob/mcino-Introduction-to-Git-and-GitHub.git denied to DuvallRob.
fatal: unable to access 'https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git/': The requested URL returned error: 403
theia@theia-duvallrobert:/home/project/mcino-Introduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': 
Password for 'https://github.com': 
remote: No anonymous write access.
fatal: Authentication failed for 'https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git/'
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': DuvallRob
Password for 'https://DuvallRob@github.com': 
remote: Permission to DuvallRob/mcino-Introduction-to-Git-and-GitHub.git denied to DuvallRob.
fatal: unable to access 'https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git/': The requested URL returned error: 403
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git push origin bug-fix-typo
Username for 'https://github.com': DuvallRob 
Password for 'https://DuvallRob@github.com': 
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 312 bytes | 312.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote: 
remote: Create a pull request for 'bug-fix-typo' on GitHub by visiting:
remote:      https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub/pull/new/bug-fix-typo
remote: 
To https://github.com/DuvallRob/mcino-Introduction-to-Git-and-GitHub.git
 * [new branch]      bug-fix-typo -> bug-fix-typo
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git merge bug-fix-typo
Already up to date.
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ git merge bug-fix-typo
Updating ad95b0a..f74edf6
Fast-forward
 README.md | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
theia@theia-duvallrobert:/home/project/mcino-In
troduction-to-Git-and-GitHub$ 

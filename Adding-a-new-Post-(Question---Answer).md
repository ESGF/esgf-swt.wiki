First make sure you have a working copy of the repo, the site is built using [jekyll] and [github-pages]

1. Install Ruby / Gem manager / Jekyll
  * I'll leave this up to you feel free to ask for help
2. Fork the repo
  * In your fav browser go to https://github.com/ESGF/esgf-swt (make sure your [logged in][li] have you set up [two step authentication][tsa]?)
  * Click `Fork`
3. Clone your repo (make sure you have updated your [ssh key][sk])

        cd /to/some/working/space
        git clone git@github.com:username/esgf-swt 
    
3. Create a new FAQ (enter the actual date please)(use any editor)

        cd esgf-swt
        vim _post/2015_01_27-name-of-question.markdown

4. Copy this template

5. Paste and complete template
6. Test
7. Make a merge request

[li]: https://github.com/login
[tsa]: https://github.com/blog/1614-two-factor-authentication
[sk]: https://help.github.com/articles/generating-ssh-keys/
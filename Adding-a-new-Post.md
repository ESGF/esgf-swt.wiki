First, make sure you have a working copy of the repo. The site is built using [jekyll] and [github-pages].

1. Install `ruby`, the `gem` package manager, and `jekyll`
  * I'll leave this up to you; feel free to ask for help!
2. Fork the repo
  * In your favorite browser go to https://github.com/ESGF/esgf-swt (make sure you're [logged in][li]. Have you set up [two step authentication][tsa]?)
  * Click `Fork`
3. Clone your repo (make sure you have updated your [ssh key][sk])

        cd /to/some/working/space
        git clone git@github.com:username/esgf-swt 
    
4. Create a new FAQ (enter the actual date please)(use any editor)

        cd esgf-swt
        vim _post/2015_01_27-name-of-question.markdown

5. Copy this template

        ---
        layout: post                              #<-- don't touch
        title:  "Add your title here"             #<-- keep the quotes " ... "
        categories: openid, pcmdi3                #<-- No quotes, comma separated tags
        date:   2015-01-27 09:05:12               #<-- current date and time
        author: Your Name                         #<-- Replace with the name you want associated with the question
        ---

        ### Question
        Enter the question that you want to answer here

        ### Answer
        Enter the answer to the question here

        ### Solution
        This section is optional, but if there are any work-arounds, or other ways to not have this problem, that could go here.

6. Paste and fill in template
7. Need a crash-course in Github Flavored MarkDown? [Here's a tutorial][ci].
8. Test

        jekyll build
        jekyll serve

9. Push to your fork on GitHub
  * Once you have the page looking the way you want it:

        pwd
        cd /to/some/working/space/esgf-swt
        git status
        # output showing you added one file
        git commit -am "Adding question X"
        git push

10. Make a pull request
  * Go to the main repo: https://github.com/esgf/esgf-swt
  * Click the green `Make a Pull Request` button

[jekyll]: http://jekyllrb.com/
[github-pages]: https://pages.github.com/
[li]: https://github.com/login
[tsa]: https://github.com/blog/1614-two-factor-authentication
[sk]: https://help.github.com/articles/generating-ssh-keys/
[ci]: https://help.github.com/articles/github-flavored-markdown/
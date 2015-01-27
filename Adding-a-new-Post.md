First make sure you have a working copy of the repo, the site is built using [jekyll] and [github-pages]

1. Install Ruby / Gem manager / Jekyll
  * I'll leave this up to you feel free to ask for help
2. Fork the repo
  * In your fav browser go to https://github.com/ESGF/esgf-swt (make sure your [logged in][li]. Have you set up [two step authentication][tsa]?)
  * Click `Fork`
3. Clone your repo (make sure you have updated your [ssh key][sk])

        cd /to/some/working/space
        git clone git@github.com:username/esgf-swt 
    
4. Create a new FAQ (enter the actual date please)(use any editor)

        cd esgf-swt
        vim _post/2015_01_27-name-of-question.markdown

5. Copy this template

        ---
        layout: post                              <--don't touch
        title:  "Add your title here"             <-- keep the quotes " ... "
        categories: openid, pcmdi3                <-- No quotes, comma separated tags
        date:   2015-01-27 09:05:12               <-- current date and time
        author: Your Name                         <-- no really your name
        ---

        ###Question
        User Question is blah? `example code`

        ###Anwser
        Question Answer is, it does not work that way!

        ###Solution
        May not need this section but if they can do a work around this makes scenes to me.

6. Paste and complete template
7. Need a crash course in Github flavored MarkDown? [Check it][ci]
8. Test

        jekyll build 
        jekyll s

9. Push to local repo
  * once it works and looks the way you like

        pwd
        /to/some/working/space/esgf-swt
        git status
        output showing you added one file
        git add _post/date-title.markdown
        git commit -am "adding question blah"
        git push

10. Make a pull request
  * https://github.com/esgf/esgf-swt
  * click the green make a pull request button

[li]: https://github.com/login
[tsa]: https://github.com/blog/1614-two-factor-authentication
[sk]: https://help.github.com/articles/generating-ssh-keys/
[ci]: https://help.github.com/articles/github-flavored-markdown/
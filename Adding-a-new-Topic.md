1. Create a topic page

        cp wget.html FILENAME.html  //where FILENAME is the search term / topic

  * In FILENAME.html change this line

          {% if post.categories contains 'wget' %} 

    to

        {% if post.categories contains 'FILENAME' %} 

  * Save file


2. Adding File to Topic Field
  * Edit the file `_includes/header.html` near the bottom of the file is `<h5>Topics:</h5>` add this line in where `FILENAME` is the name of the file your adding a link to 

          <a href="{{ '/FILENAME/' | prepend: site.baseurl }}" class="list-group-item"> FILENAME </a>

  * Save file

3. Test

        jekyll build
        jekyll serve
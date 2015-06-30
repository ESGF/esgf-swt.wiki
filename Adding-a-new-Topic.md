**note** this is under the assumption you have already created the page if not start [here](#)
edit the file `_includes/header.html` near the bottom of the file is a `<h5>Topics:</h5>` add this line in where `FILENAME` is the name of the file your adding a link to

    <a href="{{ '/FILENAME/' | prepend: site.baseurl }}" class="list-group-item"> FILENAME </a>
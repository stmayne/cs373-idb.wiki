# Superheroes
Superheroes API is a way to access information about Marvel superheroes and villains, including characters,
comic books, and TV shows. The API specification is detailed [here](http://docs.superheroes.apiary.io/).

# How To Use
The three endpoints are: http://superheroes-idb.tk/characters/{id}, http://superheroes-idb.tk/comics/{id}, http://superheroes-idb.tk/shows/{id}. The id is optional. If you provide an id, you will get the data for that specific object in that domain. If you omit an id, you will get a list of all objects in that domain. The response will be a JSON object containing either a dictionary(for individual objects), or a list of dictionaries(for collections).

# Characters
Characters from the **Superheroes DB**

##Character List [/characters/]
A list of all characters in the database. The list is inside a dictionary and can be accessed using the
"Characters" key. The list contains the names and ids of each character in the database. The id can be
used to look up a character or link to a page.

##Character Data [/characters/{id}]
Info on a given character in the Marvel universe with ID of id. The info is in a dictionary with keys such as
"aliases" and "name." Also contains a list of related comics at the key "comics" and related shows
at the key "shows."

# Comic Books
Comic Books from the **Superheroes DB**

##Comic Book List [/comics/]
A list of all comic books in the database. The list is inside a dictionary and can be accessed using the
"Comics" key. The list contains the names and ids of each comic in the database. The id can be
used to look up a comic or link to a page.

##Comic Book Data [/comics/{id}]
Info on a given Marvel comic book with ID of id. The info is in a dictionary with keys such as
"issues" and "name." Also contains a list of related characters at the key "characters."

# TV Shows
TV Shows from the **Superheroes DB**

##TV Show List [/shows/]
A list of all TV shows in the database. The list is inside a dictionary and can be accessed using the
"Shows" key. The list contains the names and ids of each show in the database. The id can be
used to look up a show or link to a page.

##TV Show Data [/shows/{id}]
Info on a given Marvel TV show with ID of id. The info is in a dictionary with keys such as
"broadcaster" and "name." Also contains a list of related characters at the key "characters."
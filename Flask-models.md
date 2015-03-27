We made Flask models to represent three categories of content: Characters, Comics, and TV shows. The models generally mirror how the content is stored in the database. and the API uses them to serve the data to the website.



## Characters
A model representing a superhero, villain, or other character.

Each character contains the following data:
* **id**: test
* **name:** the name of the character
* **universe:** the universe the character exist in
* **aliases:** any other names the character goes by
* **alignment:** what side the character is on
* **gender:** the gender of the character
* **powers:** what special powers the character has
* **description:** a description of the character
* **picture:** a URL to the characters picture
* **comics:** related comics to the character
* **tvshows:** related TV shows to the character

##Comics
A model representing a Marvel comic

Each comic contains the following data:
* **name:** the name of the comic
* **volume:** the comic's volume number
* **pubdate:** the date the comic was published
* **universe:** the universe the comic takes place in
* **description:** a description of the comic
* **nuissues:** the number of issues

##TvShows
A model representing a Marvel TV show

Each show contains the following data:
* **name:** the name of the show
* **date:** when the show aired
* **universe:** the universe the show takes place in
* **description:** a description of the show
* **nuseasons:** the number of seasons of the show
* **nuepisodes:** the number of episodes of the show
* **broadcast:** the network the show is/was broadcasted on
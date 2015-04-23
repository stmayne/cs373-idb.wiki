We made Flask models to represent three categories of content: Characters, Comics, and TV shows. The models generally mirror how the content is stored in the database. and the API uses them to serve the data to the website. 



## Characters
A model representing a superhero, villain, or other character.

Each character contains the following data:
* **id**: the id of the character in the database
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
* **id**: the id of the comic in the database
* **name:** the name of the comic
* **volume:** the comic's volume number
* **pubstart:** the date the comic was first published
* **pubend:** the date the comic's publication ended
* **universe:** the universe the comic takes place in
* **description:** a description of the comic
* **issues:** the number of issues

##TvShows
A model representing a Marvel TV show

Each show contains the following data:
* **id**: the id of the show in the database
* **name:** the name of the show
* **startdate:** when the show first aired
* **enddate:** when the show first aired
* **universe:** the universe the show takes place in
* **description:** a description of the show
* **seasons:** the number of seasons of the show
* **episodes:** the number of episodes of the show
* **broadcaster:** the network the show is/was broadcasted on


Two separete objects where created: "CharacterTvShowXRef" and "CharacterComicXRef". These two objects are used to represent relationships between our models while allowing more data to be added to the relationships.

##CharacterTvShowXRef
Object that represents the many-many relationship between Character and TvShow

* **character_id:** id of the character
* **tvshow_id:** id of the tvshow 
* **description:** small description of the nature between the relationship
* **tvshow:** actual relationship to the tvshows, this is a list of tvshows

##CharacterComicXRef
Object that represents the many-many relationship between Character and Comic

* **character_id:** id of the character
* **comic_id:** id of the comic 
* **description:** small description of the nature between the relationship
* **comic:** actual relationship to the comics, this is a list of comics
<h3><a href="https://github.com/stmayne/cs373-idb/wiki/Home/">Back To Homepage</a></h3>

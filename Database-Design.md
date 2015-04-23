<img src="http://i.imgur.com/D7og2uu.jpg"/>
> UML diagram for Super Hero idb datatbase

<h2>Tables</h2>
<ul>
 <li>
   <h3>Comics</h3>
    <ul><h4>Rows:</h4>
     <li><h5>id - Integer</h5>
     <p>Unique ID for this comic</p></li>
     <li><h5>name - String</h5>
     <p>The name of this comic book series</p></li>
     <li><h5>pubstart - String</h5>
     <p>The date during which this comic was first published</p></li>
     <li><h5>pubend - String</h5>
     <p>The date during which this comic's publication ended</p></li>
     <li><h5>Universe - String</h5>
     <p>The Universe in which this comic book mostly exists</p></li>
     <li><h5>Description- String</h5>
     <p>A short description of this comic book series</p></li>
     <li><h5>issues- Integer</h5>
     <p>The number of issues in this comic book series</p></li>
    </ul>
  </li>
 <li>
  <h3>Characters</h3>
    <ul><h4>Rows:</h4>
     <li><h5>id - Integer</h5>
     <p>Unique ID for this character</p></li>
     <li><h5>name - String</h5>
     <p>The name of this comic book series</p></li>
     <li><h5>aliases- PickleType</h5>
     <p>A list of other names/alter egos for this character separated by commas</p></li>
     <li><h5>alignment- String</h5>
     <p>The alignment of the character (eg: hero, villain, other)</p></li>
     <li><h5>gender- String</h5>
     <p>The gender of this character</p></li>
     <li><h5>powers- PickleType</h5>
     <p>A short description of the super powers of this character</p></li>
     <li><h5>description- String</h5>
     <p>A short description of the character</p></li>
     <li><h5>picture- String</h5>
     <p>A list of links to images for the profile page of this character separated by commas</p></li>
    </ul>
 </li>
<li>
   <h3>TvShows</h3>
    <ul><h4>Rows:</h4>
     <li><h5>id - Integer</h5>
     <p>Unique ID for this television show</p></li>
     <li><h5>name - String</h5>
     <p>The name of this television show</p></li>
     <li><h5>startdate - String</h5>
     <p>The date during which this television show first broadcasted</p></li>
     <li><h5>enddate - String</h5>
     <p>The date during which this show's broadcast ended</p></li>
     <li><h5>Universe - String</h5>
     <p>The Universe in which this television show mostly exists</p></li>
     <li><h5>Description- String</h5>
     <p>A short description of this television show</p></li>
     <li><h5>issues- Integer</h5>
     <p>The number of issues(episodes) in this television show</p></li>
    </ul>
  </li>
<li>
   <h3>CharacterTvShowXRef</h3>
    <ul><h4>Rows:</h4>
     <li><h5>character_id - Integer</h5>
     <p>Unique ID of the character in the relationship</p></li>
     <li><h5>tvshow_id - String</h5>
     <p>Unique ID of the tvshow in the relationship</p></li>
     <li><h5>description - String</h5>
     <p>Small description of the nature of the relation</p></li>
     <li><h5>tvshow - Relationship</h5>
     <p>Relationships of the character to many tvshows</p></li>
    </ul>
  </li>
<li>
   <h3>CharacterTvComicXRef</h3>
    <ul><h4>Rows:</h4>
     <li><h5>character_id - Integer</h5>
     <p>Unique ID of the character in the relationship</p></li>
     <li><h5>comic_id - String</h5>
     <p>Unique ID of the comic in the relationship</p></li>
     <li><h5>description - String</h5>
     <p>Small description of the nature of the relation</p></li>
     <li><h5>comic - Relationship</h5>
     <p>Relationships of the character to many comics</p></li>
    </ul>
  </li>
</ul>
<li>
  <h1>Design</h1>
  <p>Since the Marvel universe is very large, encompasing many different forms of media and even many more characters.We choose to implement the Characters , Comics and TV Show entities in an effort to make the relationships between them show.

For the Characters we choose some of the most basic elements that each superhero/villan has ,i.e Powers, Universe, Aliases, etc. 

For the TV Shows we chose elements that one might be looking for when searching for TV Show such as : date of broadcasting, number of episodes , number of season , etc.

Similarly with comics we chose elements that one might look for in a Comic book : date of publication, number of volumes, number of issues, etc.

For our relationships we opted to use Association Objects over typical Link Tables because this allowed us to add more information in the relationship, such as a description that describes the nature of the relationship between the two entietes.

This also allows us for easy backreference , so that our api code becomes cleaner and more efficient.

  </p>
</li>

<h3><a href="https://github.com/stmayne/cs373-idb/wiki/Home/">Back To Homepage</a></h3>
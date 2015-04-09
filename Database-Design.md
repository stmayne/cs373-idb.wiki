<img src="https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpa1/v/t34.0-12/11082882_10206515292907726_894752409_n.jpg?oh=c44b004b3e63194183e9fe95a16afab0&oe=55160D63&__gda__=1427573042_02f4e7f550bb9b63a8fa2859755d16e3"/>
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
     <li><h5>nuissues- Integer</h5>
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
     <li><h5>aliases- String</h5>
     <p>A list of other names/alter egos for this character separated by commas</p></li>
     <li><h5>alignment- String</h5>
     <p>The alignment of the character (eg: hero, villain, other)</p></li>
     <li><h5>gender- String</h5>
     <p>The gender of this character</p></li>
     <li><h5>powers- Integer</h5>
     <p>A short description of the super powers of this character</p></li>
     <li><h5>description- Integer</h5>
     <p>A short description of the character</p></li>
     <li><h5>picture- Integer</h5>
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
     <li><h5>nuissues- Integer</h5>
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
<h3><a href="https://github.com/stmayne/cs373-idb/wiki/Home/">Back To Homepage</a></h3>
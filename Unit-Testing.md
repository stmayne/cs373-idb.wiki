The unit tests begin by creating the tables. After all unit tests have run, cleanup is performed by dropping all tables.

# Characters

## test_Characters_1
A Character is created and then an assertion is run that checks that the returned object is in fact of type Character.

## test_Characters_2
A Character is created. It is then added to the Characters table in the database. Next, an assertion checks that the character was in fact added by querying the database and examining the result. Finally, the character is removed and an assertion checks that the removal was successful by again querying the database for the character.

## test_Characters_3
Two identical Characters are created. Similarly to the second test, the first Character is added to the database. When the second Character is added, the database, if correctly configured, should throw an integrity error because Character names are supposed to be unique. There is a try-except-finally section here that assures that the database performs as expected. Finally, a rollback is performed on the database after the exception, and an assertion checks that nothing was added (since a rollback was performed).

# Comics

## test_Comics_1
A Comic is created and then an assertion is run that checks that the returned object is in fact of type Comic.

## test_Comics_2
A Comic is created. It is then added to the Comics table in the database. Next, an assertion checks that the character was in fact added by querying the database and examining the result. Finally, the character is removed and an assertion checks that the removal was successful by again querying the database for the character.

## test_Comics_3
Two identical Comics are created. Similarly to the second test, the first Comic is added to the database. When the second Comic is added, the database, if correctly configured, should throw an integrity error because Comic names are supposed to be unique. There is a try-except-finally section here that assures that the database performs as expected. Finally, a rollback is performed on the database after the exception, and an assertion checks that nothing was added (since a rollback was performed).

# Tv Shows

## test_Tv Shows_1
A Tv Show is created and then an assertion is run that checks that the returned object is in fact of type Character.

## test_Tv Shows_2
A Tv Show is created. It is then added to the Tv Shows table in the database. Next, an assertion checks that the character was in fact added by querying the database and examining the result. Finally, the character is removed and an assertion checks that the removal was successful by again querying the database for the character.

## test_Tv Shows_3
Two identical Tv Shows are created. Similarly to the second test, the first Tv Show is added to the database. When the second Tv Show is added, the database, if correctly configured, should throw an integrity error because Tv Show names are supposed to be unique. There is a try-except-finally section here that assures that the database performs as expected. Finally, a rollback is performed on the database after the exception, and an assertion checks that nothing was added (since a rollback was performed).

# Characters to TV Shows relationship

## test_CharactersXTvShows_1
Both a character and tvshow are created, and asserted that they are correctly commited to the database. Then a CharacterTvShowXRef object is created with the ids of the created character and tvshow. The reference is then commited and asserted that the CharacterTvShowXRef table contains that reference.

## test_CharactersXTvShows_2
One tvshow is created along with one character. Next, an assertion checks that the two created objects are correctly located in the database. Then, one CharacterTvShowXRef object is created for the relationship between the character and the tvshow. A query to the database to retrieve the created character and tvshow is then made and assertions to show that the character has one tvshows and that the tvshow has only one character is made.

## test_CharactersXTvShows_3
Two tvshows are created as well as one character. Next, an assertion checks that the three created objects are correctly located in the database. Then, two CharacterTvShowXRef objects are created (one for each tv show) each mapping to the same character. A query to the database is made to retrieve the created character and two tvshows. Then assertions are made to show that the character has two tvshows and that the tvshows each has only one character.

# Characters to Comics relationship

## test_CharactersXComics_1
Both a character and comic are created, and asserted that they are correctly commited to the database. Then a CharacterComicXRef object is created with the ids of the created character and comic. The reference is then commited and asserted that the CharacterComicXRef table contains that reference.

## test_CharactersXComics_2
One comic is created along with one character. Next, an assertion checks that the two created objects are correctly located in the database. Then, one CharacterComicXRef object is created for the relationship between the character and the comic. A query to the database to retrieve the created character and comic are then made as well as assertions to show that the character has one comic and that the comic has only one character is made.

## test_CharactersXComics_3
Two comics are created as well as one character. Next, assertions check that the three created objects are correctly located in the database. Then, two CharacterComicXRef objects are created, one for each tv show, each mapping to the same character. A query to the database is made to retrieve the created character and the two comics. Then assertions are made to show that the character has two comics and that each comic has only one character.

# API Characters

## test_apiCharacters_1
A call to getCharacterData on id 1 is made and the returned data string is loaded into a dictionary as a JSON. Assertions are then made to ensure that the data returned is the data expected.

## test_apiCharacters_1
A call to getCharacterData on id 1 is made and the returned data string is loaded into a dictionary. Assertions are then made to ensure that the data returned is the data expected.

## test_apiCharacters_2
A call to getCharacterData on two ids are made and the returned data string is each loaded into a dictionary. The keys are then looped to make sure that all the keys also appear on the other character. The same is done for the other character.

## test_apiCharacters_3
A call to getCharacterData without an index is made and the resulting JSON is loaded as a dictionary. Assertions are then made to ensure that the dictionary has only one element. Then the "Characters" are loaded into another dictionary. Assertions are then made to ensure that there are the 10 characters in the database.


# API Comics

## test_apiComics_1
A call to getComicsData on id 1 is made and the returned data string is loaded into a dictionary as a JSON. Assertions are then made to ensure that the data returned is the data expected.

## test_apiComics_2
A call to getComicsData on two ids are made and the returned data string is each loaded into a dictionary. The keys are then looped to make sure that all the keys also appear on the other comic. The same is done for the other comic.

## test_apiComics_3
A call to getComicsData without an index is made and the resulting JSON is loaded as a dictionary. Assertions are then made to ensure that the dictionary has only one element. Then the "Comics" are loaded into another dictionary. Assertions are then made to ensure that there are the 10 comics in the database.


# API Shows
## test_apiShows_1
A call to getShowData on id 1 is made and the returned data string is loaded into a dictionary as a JSON. Assertions are then made to ensure that the data returned is the data expected.

## test_apiShows_2
A call to getShowData on two ids are made and the returned data string is each loaded into a dictionary. The keys are then looped to make sure that all the keys also appear on the other show. The same is done for the other show.

## test_apiShows_3
A call to getShowData without an index is made and the resulting JSON is loaded as a dictionary. Assertions are then made to ensure that the dictionary has only one element. Then the "Show" are loaded into another dictionary. Assertions are then made to ensure that there are the 10 show in the database.

# Search

## test_andSearch_1
A Character model and a list of search words with only one element are made. andSearch() is then called on the model and the searchWords list that we just created. We assert that the results from the function call is a list and that the elements of the list are dictionaries.

## test_andSearch_2
A Character model and a list with two elements of search words are made. andSearch() is then called on the model and the searchWords list that we just created. Assertions are made to ensure that the character returned by our function call is indeed the character expected based on both elements on the list of searchWords.

## test_andSearch_3
A Comic model and a list of search words are made. andSearch() is then called on the model and the searchWords list that we just created. Assertions are made to ensure that the comic returned by our function call is indeed the comic expected based on the elements on the list of searchWords.

## test_andSearch_4
A Character model and a list with two elements of search words with only two elements are made. orSearch() is then called on the model and the searchWords list that we just created. We assert that the results from the function call is a list and that the elements of the list are dictionaries.

## test_andSearch_5
A Comic model and a list with two elements of search words are made. orSearch() is then called on the model and the searchWords list that we just created. Assertions are made to ensure that the character returned by our function call is indeed the comic expected based on at least element on the list of searchWords.

## test_andSearch_6
A Character model and a list with two elements of search words with only two elements are made. orSearch() is then called on the model and the searchWords list that we just created.  Assertions are made to ensure that the character returned by our function call is indeed the character expected based on at least one element on the list of searchWords.

<h3><a href="https://github.com/stmayne/cs373-idb/wiki/Home/">Back To Homepage</a></h3>

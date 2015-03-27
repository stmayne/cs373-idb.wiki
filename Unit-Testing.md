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
Lok Tin created this project during his first year studying in The University of British Columbia, specifically in the course CPSC 210.

This project, programmed with Java, is a database for storing information on Warhammer 40,000 characters. The user will be provided with a menu that allows them to view the list of characters currently in the database, add a new character, remove a character, load characters from a saved file, and even read a small legend about the universe of Warhammer 40,000.

Features:  
- Able to contain an arbitrary number of characters.
- Remove added characters.
- Load characters from a saved file.
- Save current characters in the database to a file.
- Edit individual fields of any character.
- Add quotes to any character.
- Search for specific character by name.
- Characters from specific Astartes chapters will have their chapter marking displayed on their profile.

Each character profile has the following fields of information: Name, faction, subfaction, chapter, and status. A character can also optionally include a list of quotes that they have said. Characters must not share identical names; different cases but same spelling is disallowed.

Phase 0 - Coming up with project idea.  
Phase 1 - Basic modelling and user interface.  
Phase 2 - Improved character creation process and data persistence.  
Phase 3 - Implemented graphical user interface. Allows cycling from first character to last character and vice versa.  
Phase 4 - Not yet started.

The database comes with four premade characters. Upon loading the provided save file (`data\characterdatabase.json`), a few more premade characters will be added into the database. All of these premade characters are lore-accurate.
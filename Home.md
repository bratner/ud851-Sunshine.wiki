#Summaries and notes

## Menus

Add a directory in the "res" (resources) part of the project. 
Put the menu XML files over there. 
When Activity starts a menu instance is created so to add options to it
override onCreateOptionsMenu() and inflate the xml right there. 
getMenuInflater().inflate(R.menu.XMLFILENAME, menu).





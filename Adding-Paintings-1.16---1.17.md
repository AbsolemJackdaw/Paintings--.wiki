To add paintings, create a painting resource pack.  

Check how to create one [here](https://github.com/ArtixAllMighty/Paintings--/wiki/Create-A-painting-pack)  

### CLIENT
To install, drag and drop your painting resourcepack into the resourcepack folder.

1.16: copy the json file that contains all painting info (names and sizes) into the painting folder in your installation directory. 
if the folder isnt created yet, either create one, or run the game with the mod at least once. 


1.17: done. run the game. all should work if no errors where found.
if it doesnt work, check your latest.log for any info on errors that may have occurred. 
If you edited your json file with paintings in , make sure to delete it out of the painting folder equally, or the mod will not copy it over again. 

### SERVER
copy the painting json into the painting folder. the entire resourcepack does not have to be present. 


important notice for forge : 
if the server's painting entity registry does not match up with the clients, the client wont be able to connect. 
make sure your client has at least the same pack as the server.
you can have more packs installed, but wont be useable on the server you connect to.


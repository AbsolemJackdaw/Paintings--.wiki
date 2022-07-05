To add paintings, create a painting resource pack.  

Check how to create one [here](https://github.com/ArtixAllMighty/Paintings--/wiki/Create-A-painting-pack)  

### CLIENT
To install, drag and drop your painting resourcepack into the resourcepack folder.

* 1.16 : copy the json file that contains all painting info (names and sizes) into the painting folder in your installation directory. 
if the folder isnt created yet, either create one, or run the game with the mod at least once. 


* 1.17 : done. run the game. all should work if no errors where found.
if it doesnt work, check your latest.log for any info on errors that may have occurred. 
If you edited your json file with paintings in , make sure to delete it out of the painting folder equally, or the mod will not copy it over again. 
  

* 1.18.2 : **paintings++ version 9.1.2.0 and up** : done. run the game. for errors, check above. 
The CACHE FOLDER called PAINTINGS in the install directory serves only to edit or remove PAINTGS++ SUPPLIED PAINTINGS. 
The folder does not receive copies anymore, and no more paintings are read out of that folder. 

### SERVER

* _**prior to 1.18.2: paintings++ version 9.1.2.0**_ : copy the painting json into the painting folder. the entire resourcepack does not have to be present. 

* _**after 1.18.2 : paintings++ versions 9.1.2.0 and up**_ : you must include the resourcepacks in a resourcepack folder. the resourcepack can be stripped of all textures, but the painting entries will still be read out of resourcepack zip files ! 

Servers generally do not come included with a ``resourepacks`` folder. You can create this one yourself inside of the server running directory, and include the painting pack in there.  

important notice for forge : 
if the server's painting entity registry does not match up with the clients, the client wont be able to connect. 
make sure your client has at least the same pack as the server.
you can have more packs installed, but wont be useable on the server you connect to.

### Advanced options (1.18.2 and up)  
Tags :   
'anim' : adding the anim tag to a painting entry allows you to add support for animated paintings, which have files longer then one painting size.  
give the x and y values the size of the regular painting, and the anim value the size of the length of the actual file. this will allow the painting gui to crop your painting correctly and not have it show up squashed.  

New Namespace :  
you can add a namespace to your painting entry. instead of just giving it the file name , you can add a unique identifier to the name.  
This does not have to be reflected by the file !  
example : `"name" : "bobby:testpainting"`  
this moves the folder structure for this painting's file from ``assets/paintings/textures/painting`` to ``assets/bobby/textures/painting``  
This is very useful in case of suspected duplicates or to not have other packs influence your file names.  
If possible, it is advised to use this approach
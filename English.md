# But ? What do this work ?
First, download the latest release of SimpleDatabaseManager and add it depending on your mod. (either with gradle or from your IDE directly)
And that's all! From now on, let's move on to the code:

## Store data in a database
### Get a database by his name
First, you will have to get the database via its name (the creation is done automatically if you manage a non-existent db), to do this:
```JAVA
Database db = Databases.getDatabase("your_database");
```
So we created an instance of our database called "db".
### Store values
It's all very well to have a database, but it doesn't contain anything at the moment!
To assign values to it you have to do:
```JAVA
Database db = Databases.getDatabase("your_database");
db.setString("stringtest", "my test-string");
db.setInteger("integertest", 3);
db.setDouble("doubletest", 2.0);
db.setFloat("floattest", 47.9f);
db.setBoolean("booleantest", true);
```
Simple ? No ?
In fact, it's a bit like HashMap, it works with a value system, assigned to a key.
All set methods contain the key in the first argument, and the value in the second argument! 
### Read values
Well, now that we know how to store values, we have to know how to retrieve them... Otherwise the system would be useless.
Well, it's very simple:
```JAVA
Database db = Databases.getDatabase("your_database");
String str = db.getString("stringtest"); // str will be equal to "my test-string"
int integer= db.getInteger("integertest"); // integer will be equal to 3
double d = db.getDouble("doubletest"); // d will be equal to 2.0
float f = db.getFloat("floattest"); // f will be equal to 47.9f
boolean b = db.getBoolean("booleantest"); // b will be equal to true
```
Of course, the name of the variables in which you read the values does not matter (I prefer to specify it, because with someone :rolling_eyes:) 
### Store values in a player
As I told you, each player has a database dedicated to him, so you can get this famous database like this:
```JAVA
EntityPlayer player = /* Your EntityPlayer instance */;
Database playerdata = Databases.getPlayerData(player);
```
After that, since it's a database like the others, you use it, well, like the others. x)
## Databases synchronization
As mentioned in the presentation paragraph, SimpleDatabaseManager also manages the synchronization between the client and the server!
Here's how to use it:
### Playerdatas synchronization
The playerdata synchronization is managed **automatically** the client with read access to the playerdata of the player assigned to it.
To access **FROM THE CLIENT** to your playerdata, that's it:
```JAVA
DatabaseReadOnly playerData = ClientDatabases.getPersonalPlayerData();
```
:warning: Warning: Be careful, do not try to use value set methods in an instance of DatabaseReadOnly, customer databases are only accessible in read mode. You can't write in it! :warning:

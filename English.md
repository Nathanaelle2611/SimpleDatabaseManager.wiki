# But ? What does this work ?
To use the lib, you must add it to your project.
To do this nothing simpler, you can go by gradle.
Edit your `build.gradle` to add it:
```GROOVY
repositories{
    maven{
        name = "CurseForge"
        url = "https://minecraft.curseforge.com/api/maven/"
    }
}
dependencies {
    compile 'simpledatabasemanager:simpledatabasemanager:VERSION' 
    //For example: compile 'simpledatabasemanager:simpledatabasemanager:1.0' 
}
```
And that's all! From now on, let's move on to the code:

# Get a database by his name
First, you will have to get the database via its name (the creation is done automatically if you manage a non-existent db), to do this:
```JAVA
Database db = Databases.getDatabase("your_database");
```
So we created an instance of our database called "db".
# Store values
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
# Read values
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
# Store values in a player
As I told you, each player has a database dedicated to him, so you can get this famous database like this:
```JAVA
EntityPlayer player = /* Your EntityPlayer instance */;
Database playerdata = Databases.getPlayerData(player);
```
After that, since it's a database like the others, you use it, well, like the others. x)
# Databases synchronization
As mentioned in the presentation paragraph, SimpleDatabaseManager also manages the synchronization between the client and the server!
Here's how to use it:
## Playerdatas synchronization
The playerdata synchronization is managed **automatically** the client with read access to the playerdata of the player assigned to it.
To access **FROM THE CLIENT** to your playerdata, that's it:
```JAVA
DatabaseReadOnly playerData = ClientDatabases.getPersonalPlayerData();
```
## Databases Synchronization
Unlike player-datas, databases are not automatically synchronized! The client-side doesn't need to know everything! (Even less if you put sensitive information in it!)
This does not mean that it is not possible, no, it is simply you who must choose which databases to synchronize.
### Automatic synchronization, for all players
You can share a database with all players like this:
```JAVA
SyncedDatabases.add("ma_db"); // Add a db to the automatic sync.
SyncedDatabases.remove("ma_db"); // Remove a db from the automatic sync.
```
The databases present in will therefore be accessible for reading by all players on the server.
You can of course as shown above remove a database from this program. Be careful, however, when you remove a database, it is always present on the client in the state it was in before you desynchronized it.
### Manual synchronization of a database for a defined list of players
For data security reasons, do you want to make a database accessible by only certain players in particular? Don't worry about it. You can send a database to a specific player like this:
```JAVA
EntityPlayerMP player = /* Your EntityPlayerMP instance */;
Database db = Databases.getDatabase("my_db");
SyncedDatabases.sendDatabaseToPlayer(db, player);
```
:warning: As you can see, this synchronization is manual, if you want it to be always up to date on the client, send the database as soon as you make a modification, in order to guarantee the client a database identical to that of the server :warning:

### Read data from a synchronized database from the client
From the client, **you cannot** and should not** attempt to access a database via Databases.getDatabase(name). It is necessary to go through ClientDatabases.getDatabase(name).
As an example:
```JAVA
DatabaseReadOnly db = ClientDatabases.getDatabase("ma_db");
```

***

:warning: Warning: Be careful, do not try to use value set methods in an instance of DatabaseReadOnly, customer databases are only accessible in read mode. You can't write in it! :warning:

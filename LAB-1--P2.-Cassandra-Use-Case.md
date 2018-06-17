### Lab-1 P2 
## Investigating Spotify W/ Cassandra.

 For this lab we dive into the intricacies and use cases of Cassandra for the Music giant Spotify.
*The use case we are investigating within Spotify will be how, other than streaming from the server do they ('On a very small scale') use Cassandra to visualize and store their data. Lets take a look.

![Beginning](https://i.imgur.com/luPrGTc.jpg)
-As you can see here above I am initially creating the namespace for songs and then because I want a rapid lookup on the most general field people would be looking for I created an ui_index onto the song_name. This will greatly improve our queries speeds in the future. which will also be visible in the screen_shot below.

![part2](https://i.imgur.com/THSsZN4.jpg)
## DESCRIBED TABLE/KEYSPACE
Shown above is basic descriptions of the table I am creating to perform functional queries on which I will be inserting a single record in to show the use case. Now you may be wondering why I modeled the table this way instead of another. Keeping the UUID as id is preferable so there is no conflicts on insert, since this is NoSQL duplication doesn't matter and the more data the better as you can select distinct even if you have multiple records. (HINT: having multiple highly available nodes #1 Reason Spotify **streaming** service went to Cassandra.) The other columns I just have set as varchar as many different values could be possible and I want to allow for flexing.
# Query-1
![](https://i.imgur.com/0W7TEHd.png)
Easily a top query that is probably performed in their Database daily where a user would want a song listed via Genre.

# Query-2
![](https://i.imgur.com/18gHMMY.png)
With this Query a user might want to search through the spotify list of music for whats trending. Which we can attribute to a value given from others. We are going to say that a good stream is above a Rating of 4 (Scaled 1-5). 

# Query-3
![](https://i.imgur.com/wUeChSO.png)
This last query could be for wanting a specific songs that their favorite artist has come out with. With alot of users probably having favorite artists, it almost might be a good idea to add another index to the artist_name as well for fast look-ups! Lets see what that would look like!
# CREATE INDEX (index-name-here) ON (table)((field))
So it would look like according to our model Create index (artist_name_idx) on song(artist_name);

## So Why CASSANDRA for Spotify?
 -Coming from POSTGREs DB. it was an easy decision for the switch to Cassandra. Spotify a live streaming music service needed a (Highly available, easily scalable) service for maximum uptime. so as more users tune in they can add as many nodes across the country for low latency connections to streaming music. and with Cassandra the replication factor enabled them to do so, with the promise of elastic servers that could grow at a moments notice. So it's not wonder that Cassandra is a thriving Big Data Structure in todays model.
-END



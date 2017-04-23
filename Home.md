**Coordinate Check:-**

Idea for deciding if a region is in a location: -
•	First, we add the regions and score them.
•	Nest we test it by adding locations
•	With the latitude and longitude of the location, I calculate the distance to each point in the database in terms of law of cosines. In a general scenario when we have lot of entries this is not a good thing as it might reduce efficiency. However, in this case since our entries are limited, we can with little loss in efficiency.
•	The distances are stored in a list which is then sorted in ascending order.
•	From this we can pick the nearest location.
•	For finding if it exists in a region already in db, I used the search field’s data to separate out state and country. These were then checked with the entries in the db.
•	Cases: -
1.	If the location already exists in the db:-
a.	Cumulative score should include that region’s score. If one of its containing region is there in db, it should contain that as well.
b.	If location exists and no regions, the score is of the location’s.
2.	If location is not in db nor its regions are in db:-
a.	Score should be 0 indicating it is not inside the region.

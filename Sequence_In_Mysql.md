•	Sequence

	1. Can Automatic generate unique numbers
	2. Is a sharable object
	3. Can be used to create a primary key value 
	4. Replace application code 
	5. Speeds up the efficiency of accessing sequence values Replaces application code
	6. Speeds up the efficiency of accessing sequence values when cached in memory

•	How to bumped up sequence in MySql?

1.	Run a query to find out the maximum user ID currently in your table.
SELECT MAX(id) FROM user_table;

2.	Once we have the maximum user ID, then we  can set the next value for the auto-increment to be one greater than the maximum user ID. we can do this using an ALTER TABLE statement.

ALTER TABLE  user_table AUTO_INCREMENT = <max_id + 1>; 
3.	Replace <max_id + 1> with the actual value, which is the maximum user ID obtained from the previous query incremented by 1.



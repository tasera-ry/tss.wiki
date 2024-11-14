Here are manual test cases for system testing of the TSS application. The tests include steps, as well as acceptance criteria for the tests.

### Case 1: Create a SuperUser

1. User management
2. Create new user
3. Fill in the fields
	1. Ville
	2. Malli1
	3. [no email]
	4. Superuser

#### Expected result: 
A SuperUser is created and is visible in the table


### Case 2: Create a RangeOfficer

1. User management
2. Create new user
3. Fill in the fields
	1. Ville
	2. Malli1
	3. [no email]
	4. RangeOfficer

#### Expected result: 
A RangeOfficer is created and is visible in the table


### Case 3: Create an Association

1. User management
2. Create new user
3. Fill in the fields
	1. Seura1
	2. Malli1
	3. example@example.com
	4. Association

#### Expected result: 
An association is created and is visible in the table


### Case 4: Add a track

1. Edit tracks
2. Fill in the fields
	1. Shooting Track 9
	2. Outdoor 9m
	3. s 9

#### Expected result: 
A new track is created and is visible in the table


### Case 5: Change role

1. User management
2. Change role
3. Superuser -> RangeOfficer

#### Expected result: 
The role of the user is changed, along with the user rights. 
The user with updated rights is visible in the table.


### Case NN: Test Case Name
Steps:  
1.  
2.  
3.  
...

#### Expected result: 
<something happens>

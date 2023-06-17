# Events
## Create
* As a logged in user I would like to be able to create an event
* From my events log I should see a create button for me to create a new event with
* If I click on the create button I should have a modal form open for me to put my event details

## Read
* As a logged in user I should be able to see all of my future events organized by their date showing closest events at the top
* I should be able to see the name of the event and the date/time for the event
* When I hover on the event I should be able to see more details of the event

## Update
* As a logged in user, when I hover an event that I have created I should see an edit button
* When I click on edit I should have the form I used to create the event load with the existing values of my current event
* When I click submit for my edit form I should be prompted with a confirmation letting me know my existing event is being updated

## Delete
* As a logged in user, when I hover an event I should see a delete button/symbol for my event
* When I click on delete I should have a popup confirming that I am deleting my event
* If I click on confirm, I should receive a confirmation of my deletion
* If I click on cancel, I should be returned to my event log with my event still existing

# Finance

## Create
* As a logged in user, I should be able to locate an add button allowing me to input financial information
* I should have an estimated total for my account that is updated when I submit my new expense or payment
* When I click on the add I should be asked if I am adding an expense or revenue
* If I click on expense I should be prompted with a small modal that would subtract my input from my existing total
* If I click on revenue I should be prompted with a small modal that would add my input from my existing total

## Read
* As a logged in user, I should be able to see a section that displays my recent transactions.
* If I click on a transaction I should be directed to another page displaying all info from that transaction
* I should have a total for my account easily displayable if I hover my profile at anytime
* The total should be the same total displayed in my finance section

## Edit
* As a logged in user, I should be able to edit any transactions I created
* If I hover on a transaction I should see an edit button
* When I click on edit I should see my create modal loaded with the current values
* I should get a confirmation request before I can submit my edit

## Delete
* As a logged in user, I should be able to delete any transactions that I made
* As a logged in user, when hover any transactions that I created, I should see a delete button
* When I click on delete I should be prompted with a confirmation page
* If I click confirm, I should be given a message confirming my transaction was deleted
* I I click cancel, I should be reloaded to my transactions page

# Other Members

## Create
* As a logged in user, I should be able to add other users to an event
* Other members should not be required to be a site user (non-logged in users can see event details by URL if public is true)
* I should be able to add other site users to an event
* I should be able to add other site users to a group

## Read
* As a logged in user, if I own an event I should be able to see all users in the event
* As a logged in user, if I am in an event I should be able to see all users in the event with me
* As a non logged in user, I should be able to see how many people are in an event with me but not who they are

## Edit
* As a logged in user, if I own an event I should be able to edit user roles in an event/group
* If I am a group/event admin, I should be able to edit other user roles who are not admins
* If I am an admin, only an owner should be able to edit my role

## Delete
* As a logged in user, if I own an event/group I should be able to remove other members
* If I am a group/event admin/owner, I should see a delete button when I right click on other members
* If I am a group/event admin I should only be able to delete other members who are not an admin
* If am an admin, only an owner should be able to remove me from an event/group


# Task Assignment

## Create
* As a logged in user, I should be able to assign task to members I added into my event
* When I am on the details page for my event, I should see a button to add a task.
* If I click on add task, I should have a popup that allows me to select a user from events
* I should be able to give a task to any user in my event

## Read
* As a logged in user, I should be able to see all the task related to my event in the event details page
* I should be able to see all task that I have assigned
* I should be able to see all task that have been assigned to me

## Edit
* As a logged in user, I should be able to edit any task that I have assigned to a user
* I should have an edit button available for any task that I created
* If I click edit, I should be prompted with the create task for prepopulated with current values
* I should be prompted with confirmation before I can confirm my deletion
* As a user who has been assigned a task, I should be able to edit the status of the task that has been assigned to me
* I should be able to edit task comment section if I am user assigned a task

## Delete
* As a logged in user, I should be able to delete any task that I created
* If I have assigned a task to a user and I delete that task, that user should no longer have that task in their to do list
* I should not be able to delete a task that I did not create






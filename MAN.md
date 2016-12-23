This describe all the command needed to use the CLI, and the prompt that identify the mode you are in. It's also the result if you type "help" in command line.
<br><br>
<code>
LOGIN MODE<br> 
dd/mm/yyyy> -------------------------------------------------------------------

	login [USERNAME][GRID] - Trigger the login protocol
			
		USERNAME 
			Log directly to the personal account, access PERSONAL MODE.
				
				GRID 
					Log directly into GROUP MODE of the GRID specified.
	
	new - Trigger the new User login protocol
<\code>
<code>	
PERSONAL MODE<br> 
dd/mm/yyyy - currentUser> ----------------------------------------------------

	show [EVENT][DAY][MONTH][YEAR] - display the calendar specified. If no 
		arguments, show all events of the current day.
		
		event [EVENT]
		  display the details of this event, default: current year, current month, current day
			
                       day [DAY]
			  specify the day to filter the calendar, default: of the current month of the current year.
			
				month [MONTH]
					specify the month to filter the calendar, default: of the current year.
					
					year [YEAR]
						specify the year to filter the calendar.
			
						
			
		EXAMPLE: 
			>show year 2014 
				will display all the events of 2014 sorted by month. 
			>show day 28
				will display all the events of the day 28 of the current month. 
				of current year.
			>show month 09
				will display all the events of september of current year.
			>show 1994 09 28
				will display all the events of the day 28 of september 1994.
				
				
	group [GRID] - with no arg, display the list of Group the user belongs to.
	
		[GRID] 
                   access the GROUP MODE for the group specified by GRID.
			
			
	create group, event - trigger the creation protocol.
	
		group - directly access the group protocol creation.
		
		event - directly access the event protocol creation. 
</code>
<code>
GROUP MODE<br> 
dd/mm/yyyy - currentUser - workingGroup> --------------------------------------

	show - see show in PERSONAL MODE, it does the same except it display only the
		events specific to the group. 
		
	
	admin - access the ADMIN MODE for the current Group if user have permission.
	
	
	sadmin - access the SADMIN MODE for the current Group if user have 
	permission.
	
</code>
<code>
ADMIN MODE<br>
dd/mm/yyyy - currentUser - workingGroup$ --------------------------------------

	add [EVENT],[PERSON] - add something to the current group
		
		[EVENT]
			add a pre-existing event to the group. 
		
		[PERSON]
			add a person to the group based on his username.
			
	create - see "create" in personal mode it does the same.
			
	delete event [EVENT], member [USERNAME] - delete the specified event of the group.
		
		event [EVENT] - delete the specified event of the group.
                
                member [USERNAME] - delete a member of the group.

</code>
<code>			
SADMIN MODE<br>
dd/mm/yyyy - currentUser - workingGroup# --------------------------------------

	add - see the ADMIN MODE.
	
	create - see the ADMIN MODE.
	
	delete event[EVENT], member[PERSON], group - trigger the deleting protocol
		
		event [EVENT] - see the ADMIN MODE. 
		
		member [PERSON] - see the ADMIN MODE.

                group - delete the entire group. 

	permission [PERSON][PERMISSION] - set the permission of a member.

</code>
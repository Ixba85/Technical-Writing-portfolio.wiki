## Troubleshooting Calendar 

### Examples of how to troubleshoot Calendar.
This manual was made for educational purposes and proof of concepts. Probably is outdated information. 

### _Basic Troubleshooting:_

* Clear cache and cookies
* Try on the phone
* Remove the account (if the issue is on the phone)
* Try a different network
* Check in another computer 
* Incognito mode 
* Chrome should be the primary browser to work with. (if they are working on Safari is not supported)
* Always check the Calendar and resource sharing settings

### What information is useful to check:

1. Troubleshooting info of the event;
>*  Go to the event debugging URL at https://www.google.com/calendar/render?gsessionid=OK&eventdeb=1.
>*  Double click to view the affected event.
>*  Select the drop-down menu 'More Actions'.
>*  Click on the 'Troubleshooting Info'.
>*  Copy the text that appears

2. Calendar ID
>*The primary calendar is the user's email
>*The secondary calendar you can find in the settings of that calendar. In calendar.google.com.

3. If the issue is notification, request the message header (if any)

4. HAR file if there are any errors while using the interface of Google Calendar. 

### The event is not being deleted: 

1. If the owner cannot delete the event, ask the Super admin if he can delete

2. Clear cache and cookies > incógnito mode

3. Try to delete the event from the phone 

4. Use the API to delete the event 

### How to use the API

1. Get the event ID using the troubleshooting info

> * Eg. Event{eid=_79rjcp7j2pim4bb36gsj5b2kc8pj0bb12gp3gbb3cli34opi64r6ccpmcc, organizer=user@domain.org, participant=user@domain.org, actor=user@domain.org, summary=Interview - John Doe, status=CONFIRMED, seq=0, startTime=2018-05-23T15:00:00Z, endTime=2018-05-23T16:00:00Z} 

> * You will need from “eid=” until the first “comma”. 

2. Go to this page to sign in as the super admin or the affected user, [developers sign in](https://developers.google.com/calendar/v3/reference/events/delete)

3. On the right you will see 2 options, “Calendar Id” and “event Id” 
> *Calendar Id: the email address that you want to delete the event 
> *Event Id: The ID that you got with the link from above. 

4. Click execute and allow the API 

5. If you get 200, the event was deleted 

### Errors in the API

> *If you get any errors, check what kind of error. Most of the time you will see the response on the box below the error. 

### Issues with Resources: 

> *The resources have the propagation of at least 48 hours. The support article says 24 hours, but sometimes it will take longer. (sometimes)

### Common errors with resources:

1. Settings in the admin console
> *Check that in general settings the secondary calendars are not set to free/busy, this will block the resources (all of them)
If the Super admin only wants to share some resources with users. Click the box free/busy and share the calendar with the users. This will allow them to book it. 

### Notifications errors: 

Expected, sometimes they won’t get the email or the other way around. You will need the following:

1. Troubleshooting info
2. Screenshot of the email (if any)
3. You will need to ask the customer to do an Email log search. (I will put the instructions below)
4. Message header of the emails
5. Screenshot of the calendar with the event 
6. Date and time the notification was received
7. If a notification is missing, evidence that the recipient had that type of notification enabled.https://support.google.com/calendar/answer/37242?co=GENIE.Platform%3DDesktop&hl=en. (check this, is important)


### Taking HAR files:

A.  Open the Developer Tools from the menu (Menu > Tools > developer tools), or by pressing Ctrl+Shift+C on your keyboard

B. Click on the Network tab

C. Look for a round button at the top left of the Network tab. Make sure it is red. If it is grey, click it once to start recording.

D. Check the box next to the Preserve log.

E. You can use the clear button (a circle with a diagonal line through it) right before trying to reproduce the issue to remove unnecessary header information.

F. reproduce the issue.

G. Save the capture by right-clicking on the grid and choosing "Save as HAR with Content"

### Email log search:

1. Go to Reports>Audit>Email log search. 
2. Select a date range using the drop-down list, or specify a range using the calendar. The range is limited to the last 30 days. 
3. Select sender 
4. Click the search 

> You can find the full instructions in the [support article](https://support.google.com/a/answer/2618874?hl=en)


### Issues with Calendar App:

1. Request to delete the app and install it again
2. If android, delete the cache of the phone
3. Remove the account and add it again 
4. If there is a missing calendar, they need to add them manually 

# Disclaimer

This manual was made for educational purposes and proof of concepts. I'm not accountable for any unlawful, unprecedented action and any violation of ToS administered by a third party.



# DEMO Info

## App Description : 
Our app makes it easy to coordinate events for user's social circles. You can think of it as Evite but for simple events like having lunch together, doing shopping, having a sleepover. User's can categorize their contacts into shared groups like university friends, hiking buddies,  foodies, movie enthusiasts etc. Once a member is part of a group, they can reuse the group to create their own events in the future. The app will take care of sending event invite,  updating attending members,  updating event status when deadline to accept approaches. Much more convenient than trying to coordinate over text, email, group chat or phone calls.


## What problem are we solving ?
Hi everyone i am Sonali and she is Jennifer. We are the 'Social Gals' team. Our app 'Let Meet Happen' makes it easy to coordinate events for user's social circle. For example...let's say i want to host a dinner party for friends. I would invite them by either calling them, emailing them or creating a group chat. But the problem with all these invites is that responses can get lost and by the day of the event its not clear who will be attending. 

That's where our app comes in. Our App users can create groups of friends like work colleagues, hiking buddies, foodies etc. Then they can create events specific to these groups. After that our app will take care of sending event invite,  updating attending members,  updating event status based on member response or deadline to accept approaches.





Notable features:
Comparing to google calendar
1. Ability to drop a pin v/s search with an address (e.g. for hiking trails etc)
2. Creating a persistent group that you can re-use.
3. Ability of group members to use that shared group to create invites.
4. Capability to integrate with multiple social media platforms and retrieve friends.


## What features are we using
- Google /Firebase auth
- Firebase database 
- Background service / Broadcast receiver / push notifications /alarm scheduler
- Glide 
- Butterknife
- Retrolambda
- Google contacts
- Google Places API 
- Activity Transitions.

 



We need 3 running apps

2 emulators 
L: jennifer.p1210, 
M: bluedolphinz

1 physical device 
H: pizarro.concham)

## Steps:
### Start demo with RSVP deadline
H getting notification of "Deadline to RSVP is today". 
1. Click on the notification, 
2. Pending shows only 1 event
3. Click event, respond yes
4. Event goes to Upcoming tab

###  Create New Invite, 
1.  L creates a group, include M and H
2. L Creates an invite minimum 1 yes to both of them
3. Pending tab should update with the new event

### Receive Invite
1. M & H gets a notification 
2. each will login and press notification
3. app will open and show pending tab with the new invite at the top of the list

### Respond to Invite
1. M will click on the invite, choose date, respond Yes
2. H will click on the invite, respond No

### Update Status
1. M's event moves to Upcoming,  L gets notified of "Your event is now confirmed!"
2. L opens the app and sees the event moved to Upcoming

------------- different scenario ----------------
##  Steps to canceled event
*Do all A,B steps above 
1. M will click on the invite, respond No, event is deleted or moved to Canceled/Past
2. H will click on the invite, respond No  event is deleted 

### Update Status
1.  L gets notified of "Your event is canceled."






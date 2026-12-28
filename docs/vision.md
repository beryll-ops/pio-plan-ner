# Vision for this project

## Problem, current tools
    
    Problem: Need of a calendar to organize my time and prevent forgetting important things. My current calendar does not suit me that well and I need one with strict privacy policy. I do not trust any company that has to handle sensitive information, and I also need an app that will synchronize my schedule with my wife's.

## Solution, what this app will do differently

    By creating this app, I will be able to take a full control about my data and how I handle it. It will also enable me and my wife to better organize our lifes with less friction caused by mainstream solutions. It will also have something fresh that I haven't find in any other app: day zones; they will enable us to plan clearer and without guessing "what will I be doing at that time...".

## Constraints, my limitations

    I work solo, I don't rely on AI, so I am well aware of a lot of limitations. I have limited time, knowledge and focus. To make this app I've setup a system that balances workload on me, I can only assign 4 tasks as meant to be done in one week, small chunks, better to digest. I also setup a limitation on github project that I can only mark 1 task as "In progress" because otherwise I would get easily distracted. To take limitation management a step further I will make Moscow analysis to specify what has to be done and what can or shouldn't be done.  

## MoSCoW - Must, Should, Could, Won't now - list of things to include in v.1.0.0

### Must (without this feature, would you stop using this app?)

- 3 calendar view modes
    - day
    - week
    - month
- Week starts on Monday, 24-hour format
- Events
    - create
    - edit
    - delete
    - [Contents of an event]
        - `Must`
        > Title, Date, Starting hour, End hour, Category (assigning a color)
        - Should / Could
        > PRIVATE event switch
- Day Zones
    > Work, Commute, Sleep, Rest, Free, Ministry
    - Day zones are a background in day and week views
    - Separate view for editing day zones
    - Separate day zones for each person
    - In a day zone planning view, in order:
        > When are you working, How much time you spend on commutes, How much time you need for sleep / What hour you plan to sleep, How much time do you plan to spend on a service?, Remember about resting, The leftover time is gray - free time zone
    - Commutes calculate automatically based on a provided duration
- Service time summary view
    - Various goals to choose from, 30/50h
    - Goals tracked weekly
    - Simple interface for registering time spent in service
    - Timer to record time live
    - Charts
        - 1-day resolution view (day by day)
        - 1-month resolution view (month by month)
            - Column chart shows the goal and if it was fulfilled or how much time is lacking / overdone.
- Calendar view except for day/week/month modes will also have Person A/Mutual/Person B tabs
    - UI of this element can look like old physical file folders utilizing it's label for plan name
    - Day zones visible for both people
- Login page
    - E-mail + password
    - Passkey
    - Biometrics
- PWA instalation
- Offline mode and what it should provide
    - Viewing all events
    - Registering time spent in service
    - Viewing the "time spent in service" charts
    - CRUD of day zones
    - If app reconnects to internet and after trying to save offline changes it encounters conflicts, it should give user a dialog to resolve those conflicts as in git. Show both versions and let user decide which one is correct.
        - Add possibility of editing data at this point, to better merge data
- Encrypting data on the server side
- Notifications working while the app is closed
- Notifications about events
    - Notification adressing: Person A gets only Person A's notifications

### Should (it will be really useful if it exists)

- Preparing UI for a future possibility of translation (as an excercise)
- Events
    - Whole-day and Multi-day events
    - Holidays listed in calendar
        - As un-editable / immutable labels/pills or changing the day color in month view
- At the end of the week app sends you a notification with a summary of your time goal: "You completed your goal for this week, 25h to go this month" / "This week you lack 12 hours, 36h to go this month"
- Database backups as a database dump, and a script that will reconstruct the data after failure

### Could (fun additions that may or may not be in release)

- Dark and light modes
    - dark as a default one, light one later
- Events
    - [Contents]
        > Reminder, Place
    - Recurring events
        - Editing - quick choice, do you want to edit one event or a series
    - Warning about overlapping events
    - Deleted events are moved to bin from where they can be retrieved
- Day zones
     - During zone editing, reminders about insufficient amount of time assigned for rest or sleep
- In-app banner as a backup channel / redundancy in sending notifications
- Fully configurable reminder for setting up future events
- Silent hours during sleep zone, no notifications. 

### Won't Now (fun and not necessary)

- Events
    - Auto-filling event details based on what is typed into the title
- Editing someone else's events
    - To save changes, second person must approve it
- Importing events by .ics subscription
- Posiibility of wrapping the app in Capacitor for native functions later (widgets, etc.)
- Event statuses like kanban 
- Postponing reminders and notifications

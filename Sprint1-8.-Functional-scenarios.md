# Functional scenarios

FS1. Stating their interests when first entering the platform 
Persona: Group Seeker 

Execution context: It's the second week of the semester and the student has installed SENECApp and just created their account. The app does not know the user's interest yet so the recommendation list is empty. 

Persona action: The student completes the inicial form by selecting their interests and what their looking for, what program they have and which semester they at and how many hours they can dedicate per week. 

System reaction: The app stores the interest profile in the students account, runs the recommendations based on their interest using the tags, program and semester data to filter relevant communities and shows a ranking of 8-10 recommended groups. Each group shows the group name, activity, meeting frequency, expected level, member count and join button. The recommendations shows by interests, recency, community size to ensure diverse visibility. 

FS2. Evaluating a recommended group before requesting to join
Persona: Group seeker

Execution context: The student has an interest profile and the home screen is showing eight recommended groups. The student has had a negative experience before by joining a "beginner" group that turned out to be really competitive. They are cautious about commitment level.

Persona action: The student opens the profile of a recommended salsa group, reads the declared level ("beginner, no experience required"), the frequency ("Tuesdays and Thursdays, 6–8 p.m."), expected commitment ("3-4 hours per week"), the description ("We teach basic salsa steps in a fun, non-competitive environment. Open to all levels."), views photos from past events, and reads comments from current members ("Great community! Very welcoming."). They compare it against a second recommended group by opening both profiles side-by-side mentally, then tap "Request to join" on the first one.

System reaction: The app registers the student as pending member of the group, sends a request notification to the group's leaders for approval, adds the group to the student's "Pending groups" list with status "Request sent," and records the join action together with the recommendation position it came from. If the leaders approve, the student is added as a full member, the group's upcoming events are added to their event feed, they are subscribed to the group's notifications, and the status changes to "Member."

FS3. Finding something to do in a free block using context-aware event surfacing
Persona: Group seeker

Execution context: Wednesday, The student is walking out of a class in Bloque ML with a free block until 1:00 p.m. (120 minutes). Their class schedule is already into the app and location permission is granted. Connectivity on campus (WiFi in the buildings) is normal. The student's phone location services show they are near Bloque ML.

Persona action: The student opens SENECApp and looks at the "Today" view to see what they can do during their break. They see a filtered list of events that fit into their free time.

System reaction: Using the free block detected in the imported schedule (11:05 a.m. to 1:00 p.m.) and the student's current position on campus (near Bloque ML), the app surfaces only events starting within the next two hours and within walking distance, ordered by interest match score. The app hides everything that overlaps with the student's scheduled classes. Each event card displays: group name, location with distance, start time, description, and a "Save" or "I'm going" action button. The location is determined by sampling the device's location on-demand (not continuous tracking) to save battery. If the student is offline, cached event data from the last sync is shown with a note "Last updated 30 min ago."

FS4. Searching with explicit filters to find the right group
Persona: Group seeker

Execution context: The student already knows what they want: a beginner-level group that meets no more than once a week. The recommendation list on the home screen has not shown anything matching these criteria. The student has been a member of SENECApp for 2 weeks and has joined two groups already.

Persona action: The student opens the search screen, types "fotografía" in the search bar, applies two filters: level filter (select "beginner"), and commitment filter (select "once a week or less"). The search returns 4 results. The student opens two results to compare, reads the descriptions and member comments, and decides to save one of them to their "Saved groups" list to review later instead of joining immediately. They don't join because they want to think about it over the week.

System reaction: The app returns groups matching the text "fotografía" and both filters (beginner level AND once a week or less frequency). Each result shows whether it's an official university group or a student-created group. The saved group is added to the student's "Saved groups" list and can be accessed from the profile menu. The app records the search query, the filters applied, the number of results, and which results the student opened. This data is used to improve future recommendations for the student.

FS5. Acting on an event reminder and confirming attendance
Persona: Group seeker

Execution context: The student joined the salsa group after leader approval and the group has an event starting at 6:00 p.m. in the Centro Deportivo. The app is in the background and the phone is locked. The event reminder was set to send 30 minutes before the event starts. The student is at home with WiFi connectivity.

Persona action: The student receives a push notification on their lock screen: "Salsa group: Session tonight at 6:00 p.m., Centro Deportivo. I'm going?" The student opens the notification, which opens the app directly to the event detail. They see the full event info: location (Centro Deportivo, address, map), time (6:00 p.m.–8:00 p.m.), description ("Beginner salsa lesson. Learn basic steps and have fun."), and a "I'm going" button. They tap "I'm going" to confirm attendance.

System reaction: The app opens the event detail directly from the notification, marks the student as attending (RSVP status: "Going"), adds them to the attendance list the group leader will access at the door, sends the group leader a notification showing updated attendance count ("20 confirmed, 3 maybe"), and adds the event to the student's calendar for easy reference. If the student confirms attendance at 5:30 p.m. and the event is at 6:00 p.m., their RSVP is recorded with a timestamp showing they confirmed just before the event.

Path 2: Create
FS6. Publishing an interest instead of formally creating a group
Persona: Club initiator

Execution context: The student wants to start a casual climbing group, has no interest in institutional registration, and does not want to go through formalization to find out whether anyone else is interested. They have no group created in the app yet.

Persona action: The student opens the "Create" section, selects "Publish an interest" (instead of "Create a group"), and fills in: interest name ("Casual Climbing on Weekends"), short description ("We want to find climbing spots around Bogotá and explore together. No experience needed, mix of all levels."), proposed frequency ("Saturday mornings, 7:00 a.m."), expected level ("no experience required"), and tags ("climbing," "outdoors," "adventure"). They tap "Publish." The app shows an opt-in counter at zero and a "Share" button to send to friends.

System reaction: The app publishes the interest as a first-class entity in the directory (visible to all users, not just group members). The interest becomes discoverable to students whose interest profile includes the tags "climbing" or "outdoors." The system opens an opt-in counter starting at zero and displays it prominently on the interest card. The initiator can see the number of students the interest has reached so far in their profile's "My interests" section. The interest is marked as "Pending" (not yet a group) and shows the viability threshold required for promotion (e.g., "10 opt-ins needed to become a group"). The initiator can share the interest link with friends via messaging or social media.

FS7. Opting in to somebody else's interest
Persona: Group seeker

Execution context: The climbing interest from FS6 was published three days ago. The student's profile carries the "outdoors" tag, so the interest appears among their recommendations in the home feed. The interest is not a group yet (still pending), so there is no "Join" button—instead, there is an "I'm interested" button.

Persona action: The student sees the climbing interest in their recommendations, opens it to read the description and frequency, considers whether the Saturday morning time works for them, and taps "I'm interested" to express interest without formally joining yet.

System reaction: The app registers the opt-in, adds the student to the interest's subscriber list, notifies them: "You will be notified if this interest becomes a group," and increments the opt-in counter by one (now showing "2 interested"). The system checks if the opt-in count has reached the viability threshold (e.g., 10). If not, the counter continues to display. If the threshold is reached, the system automatically notifies the initiator of critical mass and initiates the promotion flow. The student can view their "Opted-in interests" list from their profile to track interests they're following.

FS8. Reaching critical mass and promoting the interest to a group
Persona: Club initiator

Execution context: Ten days after publishing, the climbing interest has accumulated opt-ins one by one as students discover it through recommendations and search. The opt-in counter has just reached 10 (the viability threshold). The interest still has no group profile yet—it's only an interest. 

Persona action: The initiator receives a push notification: "Your 'Casual Climbing' interest has reached 10 opt-ins! Promote it to a group now." They tap the notification and are guided through a promotion flow. The app shows them the list of 10 students who opted in (by first name only) so they know they have a core audience. The initiator then completes the group profile: what the group does ("We explore climbing spots around Bogotá for fun and fitness"), how often it meets ("Every Saturday, 7:00 a.m."), the expected level ("Beginner to intermediate - all welcome"), meeting location ("Meet at Monserrate parking lot, sign-up required"), and how to join ("RSVP in the app by Friday before the event"). They review and confirm. The promotion is instant.

System reaction: The app converts the interest into a group, carries the subscriber list of 10 students over as the group's initial audience (all marked as "Invited"), publishes the group profile in the directory so it can be recommended to other students, and grants the initiator the group leader role with access to the management view (publishing events, viewing attendance, messaging members). The 10 opt-in students automatically receive a notification: "The 'Casual Climbing' interest you followed is now a group! You're invited to join." The group appears on the campus event feed with the initiator's first event (if one is published immediately). The promotion is recorded in the group's history as "Promoted from interest on [date]."

FS9. Broadcasting an event to a consenting audience
Persona: Club initiator (now Group leader)

Execution context: It's the day after the promotion in FS8. The group exists and has the 10 invited members from the interest subscriber list. The leader is at home preparing to post the first climbing session. The group has never held an activity yet.

Persona action: The leader opens the group's management view and publishes the first climbing event: date, time, location, description, and capacity. The leader chooses to send an announcement to the group's subscribers.

System reaction: The app creates the event and publishes it in the group's event feed and the campus-wide event calendar. The app sends the announcement only to the 10 students on the subscriber list, not to the entire user base. However, if other students' interest profiles match the group's tags ("climbing," "outdoors"), the event is also surfaced in their "Today" or "Events for you" view based on their free blocks and location. The app shows the leader: "Event created and sent to 10 members. Reached 24 students through recommendations." The event is now visible in all members' calendars. The leader can see RSVPs as they come in.

Path 3: Sustain
FS10. Publishing a recurring event schedule for the semester
Persona: Group leader

Execution context: Start of the month, the leader is preparing the semester's schedule. The group "Casual Climbing" is now established with 25 members. The leader previously coordinated everything through a spreadsheet and posts duplicated on two social networks. They want to streamline this in the app.

Persona action: The leader opens the management view, navigates to "Events," and publishes the group's four climbing sessions for May with place, time, capacity, and difficulty level. The leader marks the first session as "Open to non-members" so new students can try it before committing to the group. The other three sessions remain "Members only."

System reaction: The app registers all four events in the calendar and sends notifications to the 25 group members announcing the monthly schedule. The app exposes the open session in the campus event feed and in the recommendations of students whose interests match climbing/outdoors, even if they are not group members. The app shows the leader: "Reached 25 members + 32 non-members through recommendations for the open session." The leader can see the total reach and can update events individually if needed. For each event, the leader can later see how many "Going," "Maybe," and "Not going" RSVPs came in.

FS11. Registering attendance in-app at the door
Persona: Group leader

Execution context: The first climbing session is starting. 22 students marked "I'm going" for this event. The leader is standing at the entrance with the phone in one hand, checking students in as they arrive. A few students are running 5-10 minutes late.

Persona action: The leader opens the SENECApp event in the management view and manually checks in students as they arrive. They see a list of confirmed attendees and can mark them as checked in by tapping their name. For students who arrive late, the leader notes the time. After the session, they save the attendance record.

System reaction: The app records attendance per student and per event, noting the check-in time. The app keeps a count of who confirmed ("I'm going") but did not show up, creating a "no-show" record for future reference. The system updates the group's attendance history with metrics: "22 out of 25 members attended (88%)," "12 non-members attended," "3 members did not show up." The leader can use this data to understand engagement and follow up with no-shows. The attendance data is stored server-side and synced when the leader has connectivity; if offline, the check-in list is stored locally and synced when the app reconnects.

FS12. Detecting drop-off in participation and re-engaging members
Persona: Group leader

Execution context: The group has held 8 climbing sessions and attendance has been captured in-app since FS11. The leader suspects participation is falling but has no concrete evidence beyond the impression that fewer people are showing up. They want to act on this data.

Persona action: The leader opens the group's management view and navigates to "Analytics" or "Membership metrics." They view an attendance trend chart showing attendance for the last 4 sessions: Session 1: 22 attendees, Session 2: 19 attendees, Session 3: 15 attendees, Session 4: 12 attendees. The trend is clearly downward. The leader also sees a list of "Inactive members" showing 5 members who were active initially but have not attended in the last 3 weeks. The leader selects these 5 members and sends them a targeted message: "We've missed you on the last three climbs! Next Saturday we're going to Chicaque. It's a great route for all levels. Hope to see you there!"

System reaction: The app displays the attendance trend as a line graph or bar chart showing the last 4+ weeks of data. The system identifies members whose attendance has dropped and marks them as "At risk." The leader can filter the membership list by "At risk" or "Inactive" to see who to re-engage. When the leader sends a targeted message, the app delivers it only to the 5 selected members, allowing the leader to personalize outreach. The app records whether these members return to a session in the following weeks, giving the leader feedback on the effectiveness of their re-engagement effort. If a member returns, the app updates their "active" status and removes the "at risk" flag.

**Contributors:** Daniel Vergara, Camilo Castilla, Nicolas Salazar, Jose Manuel Fonseca, Daniel Vargas, Luciana Bacci.
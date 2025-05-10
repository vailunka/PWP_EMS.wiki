# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

**Purpose:**
The goal is to provide a centralized and structured platform for managing event-related data. This system ensures all events are stored in one place, allowing users to easily access and interact with event information.

**For attendees:** Simply input a date and location to view all events happening at a specific time and place.

**For event creators:** Submit your event details once, eliminating the need to post or manage it across multiple platforms.

**Main Functionalities:**
The system provides core CRUD operations for event management. Users can create new events by adding key details such as the title, description, date, and location. Retrieval functionality allows users to search for events based on specific filters like date, location, or keywords. Existing events can be updated to reflect any changes in details, and events that are no longer relevant can be deleted to maintain a clean database.

Additionally, the broader ecosystem of the system includes frontend applications for web and mobile interfaces, an authentication service to manage user accounts and access controls, and a notification service for sending reminders and updates via email, SMS, or push notifications. Optional payment services handle ticket purchases or paid registrations, while third-party integrations enable seamless connections to external platforms like social media or calendar synchronization.



---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

The main concept is event, which represents an occurrence happening at a specific time and location. Each event has information such as a title, description, date, time, location, organizer, category, and tags. These are related to event but not each other.

**1. Event**
- Has a Location: An event is held at a specific location (1-to-1 relationship with Location).
- Belongs to Categories: An event can belong to one or more categories (many-to-many relationship with Category).
- Has an Organizer: An event has an organizer (1-to-many relationship with User; a user can organize multiple events).
- Can have Multiple RSVPs: Multiple users can RSVP to an event (1-to-many relationship with RSVP).
- Send Notifications: An event can have related notifications (1-to-many relationship with Notification).

**2. User**
- Can Create Multiple Events: A user can create multiple events (1-to-many relationship with Event).
- Can RSVP to Events: A user can RSVP to multiple events (many-to-many relationship with Event through RSVP).
- Can Receive Notifications: A user can receive multiple notifications related to events (1-to-many relationship with Notification).
- Has Event History: A user has a history of events they have created, attended, or marked as favorites (many-to-many relationship with Event).

**3. Location**
- Hosts Multiple Events: A location can host multiple events (1-to-many relationship with Event).

**4. Time/date**
- Event can have one time/date. A date can have multiple events (1-to-many relationship with Event).

**5. Category**
- Includes Multiple Events: A category can include multiple events (1-to-many relationship with Event).

**6. RSVP**
- Connects Users to Events: An RSVP represents a user's response to an event (many-to-1 relationship with Event and many-to-1 relationship with User).


![](https://github.com/vailunka/PWP_EMS/blob/main/image/Relationships.png)



---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

Client: One client could be example visitoulu.fi where is page for events, so site could you use our API to find out what events are happening in the city, when they are being organized, where they are being held in the city, how many people are planning on attending the different events, and retrieve event specific information to display on the site.

Service:
Enables local sports clubs to announce their home games, manage RSVPs, and send notifications to fans about game schedules and updates. The platform uses the Web API to create events by sending game details, such as date, time, teams, and location, through the Event endpoint.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

Eventbrite is a similar API that what we are doing this project. It can be justified as CRUD REST API. The core operations performed by the API revolve around creating, reading, updating, and deleting event data, which is the essence of CRUD operations. On the platform, the users can:
- Create events,
- View information about the events, such as ticket availability, location, and when the events are being held
- Update information related to the events. E.g the information related to the event
- Delete events

The Eventbrite API follows the principles of REST. It uses standard HTTP methods, stateless communication, and resource-based URLs. Eventbrite website uses their API.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

:pencil2: *Write your text here*

AI Used for formatting text.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Plan, research & write| Ville Ailunka|3| 
|Plan, research|Tommi Jokinen|1| 
|Plan, research|Jere Jacklin|1| 
|Plan, research|Joni Kemppainen|1| 
|||| 
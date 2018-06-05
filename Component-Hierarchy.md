# Functional component hierarchy
* `root`
    - `App`
       * `NavBar`
       * `MainPage`  (all other Components are rendered inside here)
       * `Footer`

# NavBar
* `NavBar`
  - `SessionButtonsContainer`
     State: session

# Session Form
* `SessionFormContainer`
  - SessionForm
    * Route: `/#/login` and `/#/signup`
    * State: `errors.login`

![Session Page](https://s26.postimg.cc/6ia6jph6x/session_page.png)
# Dashboard
* `MemberHomeHeader`
* `SearchBar` (can be reused!)
* `SearchResultGroupsIndex` (empty search criteria for new dashboard)
    - Route: `/#/groups`
    - State: `groups`, `users`
    - Components:
        * `SearchResultGroupsIndexItem`
             - State: `groups[:id]`, `users`

![DashBoard](https://s26.postimg.cc/40yfcg509/dash_board1.png)

# Calendar
* `FilterOptionsContainer`
* `Calander`
* `SearchResultEventIndex` (empty search criteria for new page) (reusable)
    * Route: `/#/events`
    * State: `events`, `users`
    * Components:
        - `SearchResultEventIndexItem` (reusable)
             * State: `events`, `users`

* `Calender`
  - `Calender`
    * Route: `/#/events`
    * State: `events`

![Calander Search](https://s26.postimg.cc/b0wqo4reh/Calander2.png)

# Group Show
* `GroupHeader`
* `EventIndexItem`(for the next event)
* `UserItem` (organizer)(reusable)
* `UserItemIndex` (members of group)(reusable)
* `EventIndexItem` (for this group) (reusable)
    * Route: `/#/groups/:groupId`
    * State: `groups`, `events`, `users`

![group show](https://s26.postimg.cc/piovyocah/Group_show2.png)

# Event Show
* `EventHeader`
* `RSVPContainer`(reusable)
* `EventInfo`
    * Route: `/#/events`
    * State: `events/:eventId`, `users`
  - `UserItemIndex` (Attendees)(reusable)
   
![EventShow](https://s26.postimg.cc/craps6hy1/Event_Show_2.png)

# Search Group/Meeting
* `GroupCategoryList`

![SearchBox](https://s26.postimg.cc/yv5oa8nih/Search1.png)

# Meeting RSVP
* `RSVPContainer`(reusable)
  - `RSVPForm`
    * Route: `/#/events/:eventId/RSVP`
    * State: `events[:id]`, `users[:id]`

![RSVP form](https://s26.postimg.cc/hhvdvdzx5/RSVP.png)
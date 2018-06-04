# General
# `App`
* NavBar
* MainPage  (all other Components are rendered inside here)
* Footer

# `Session Form`
* SessionFormContainer
  - SessionForm

![Session Page](https://s26.postimg.cc/6ia6jph6x/session_page.png)
# `Dashboard`
* MemberHomeHeader
* SearchBar (can be reused!)
* SearchResultGroupsIndex (empty search criteria for new dashboard)
  - SearchResultGroupsIndexItem

![DashBoard](https://s26.postimg.cc/40yfcg509/dash_board1.png)

# `Calendar`
* FilterOptionsContainer
* Calander
* SearchResultEventIndex (empty search criteria for new page) (reusable)
  - SearchResultEventIndexItem (reusable)
* FilterOptionsAndCalender
  - Calender

![Calander Search](https://s26.postimg.cc/b0wqo4reh/Calander2.png)

# `Group Show`
* GroupHeader
* EventIndexItem(for the next event)
* UserItem (organizer)(reusable)
* UserItemIndex (members of group)(reusable)
* EventIndexItem (for this group) (reusable)

![group show](https://s26.postimg.cc/piovyocah/Group_show2.png)

# `Event Show`
* EventHeader
* RSVPContainer(reusable)
* EventInfo
  - UserItemIndex (Attendees)(reusable)

![EventShow](https://s26.postimg.cc/craps6hy1/Event_Show_2.png)

# `Search Group/Meeting`
* GroupCategoryList

![SearchBox](https://s26.postimg.cc/yv5oa8nih/Search1.png)

# `Meeting RSVP`
* RSVPContainer(reusable)
  - RSVPForm

![RSVP form](https://s26.postimg.cc/hhvdvdzx5/RSVP.png)
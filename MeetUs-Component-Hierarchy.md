# General
## App
* NavBar
* MainPage  (all other Components are rendered inside here)
* Footer
# Session Form
* SessionFormContainer
  - SessionForm

![Session Page](https://s26.postimg.cc/6ia6jph6x/session_page.png)
# Dashboard
* MemberHomeHeaderContainer
* SearchBarContainer (can be reused!)
* SearchResultGroupsIndex (empty search criteria for new dashboard)
  - SearchResultGroupsIndexItem

![DashBoard](https://s26.postimg.cc/40yfcg509/dash_board1.png)

# Calendar
* FilterOptionsContainer
* Calander
* SearchResultEventIndex (empty search criteria for new page) (reusable)
  - SearchResultEventIndexItem (reusable)
* FilterAndCalenderContainer
  - FilterOptionsContainer
  - Calender

![Calander Search](https://s26.postimg.cc/d8qnt5ri1/Calander1.png)

# Group Show
* GroupHeadingContainer
  - GroupInfoNavContainer
* GroupInfoContainer
  - EventContainer(for the next event)
  - MoreInfoContainer
    * DescriptionOfGroup
    * UserItem (organizer)(reusable)
    * UserItemIndex (members of group)(reusable)
    * PhotosIndex
  - EventIndex (for this group) (reusable)
    * EventIndexItem (for this group) (reusable)

![group show](https://s26.postimg.cc/m3ri3pql5/group_show.png)

# Event Show
* EventHeading
  - EventIndexItem(reusable)
  - RSVPContainer(reusable)
* EventInfo
  - EventProfilePic
  - EventDetails
  - UserItemIndex (Attendees)(reusable)
  - OtherInfo
  - OtherMeetupsFromSameGroup
  - Event Date/Time/Location

![EventShow](https://s26.postimg.cc/n61om9ou1/Event_Show_1.png)

# Search Group/Meeting
* GroupCategoryIndex
* SearchResultEventIndex (reusable)
  - SearchResultEventIndexItem (reusable)

![SearchBox](https://s26.postimg.cc/yv5oa8nih/Search1.png)

# Meeting RSVP
* RSVPContainer(reusable)
  - RSVPForm

![RSVP form](https://s26.postimg.cc/hhvdvdzx5/RSVP.png)
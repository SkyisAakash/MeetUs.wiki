# General
## App
* NavBar
* MainPage  (all other Components are rendered inside here)
* Footer
# Session Form
* SessionFormContainer
  - SessionForm

![Session Page](https://s33.postimg.cc/claf6vbfj/Session_Page.png)
# Dashboard
* MemberHomeHeaderContainer
* SearchBarContainer (can be reused!)
* SearchResultGroupsIndex (empty search criteria for new dashboard)
  - SearchResultGroupsIndexItem

![DashBoard](https://s26.postimg.cc/ih2up2wzt/dash_board.png)

# Calendar
* FilterOptionsContainer
* Calander
* SearchResultEventIndex (empty search criteria for new page) (reusable)
  - SearchResultEventIndexItem (reusable)

![Calander Search](https://s26.postimg.cc/tvzbtjoq1/Calander.png)
* FilterAndCalenderContainer
  - FilterOptionsContainer
  - Calender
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

# Event Show
* EventHeading
  - EventIndexItem(reusable)
  - RSVPContainer(reusable)
* EventInfo
  - EventProfilePic
  - EventDetails
  - UserItemIndex (Attendees)(reusable)
  - OtherInfo
    * OtherMeetupsFromSameGroup
    * Sponsors
* Event Date/Time/Location

![EventShow](https://s26.postimg.cc/8h7y8tbc9/Event_Show.png)
# Search Group/Meeting
* GroupCategoryIndex
* SearchResultEventIndex (reusable)
  - SearchResultEventIndexItem (reusable)

![SearchBox](https://s26.postimg.cc/chf3l3jtl/Search.png)
# Meeting RSVP
* RSVPContainer(reusable)
  - RSVPForm
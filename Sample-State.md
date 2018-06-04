# Sample State for meetUs
```javascript
{ 
  entities : {
              users: {
                        1: {
                              id: 1,
                              name: "sky",
                              group_ids: [1, 2],
                              event_ids: [5, 7]
                           },
                        2: {
                              id: 2,
                              name: "mark",
                              group_ids: [1, 2],
                              event_ids: [5, 7]
                            }
                      },
              groups: {
                         5: {
                               id: 5,
                               title: "Social Services",
                               description: "This group is all about social services",
                               profile_picture: "./assets/pictures/group5.png",
                               photos: ["./assets/pictures/group51.png", "./assets/pictures/group52.png"],
                               event_ids: [1,2,3],
                               user_ids: [3,4,5]
                            },
                         6: {
                               id: 6,
                               title: "Health Services",
                               description: "This group is all about Health services",
                               profile_picture: "./assets/pictures/group6.png",
                               photos: ["./assets/pictures/group61.png", "./assets/pictures/group62.png"],
                               event_ids: [],
                               user_ids: [5]
                            }
                      },
              events: {
                         10: {
                                id: 10,
                                title: "Cuddle Cats",
                                description: "Cats are the best, so cuddle them",
                                profile_picture: "./assets/pictures/events/event1.png",
                                photos: ["./assets/pictures/event11.png", "./assets/pictures/event12.png"],
                                address: "205, Paws Avenue, CatTown, CA",
                                start_date: "20102018",
                                end_date: "21102018",
                                start_time: "113400",
                                end_time: "152000"
                             },
                         12: {
                                id: 12,
                                title: "Cuddle Dogs",
                                description: "Dogs are the best, so cuddle them",
                                profile_picture: "./assets/pictures/events/event12.png",
                                photos: ["./assets/pictures/event121.png", "./assets/pictures/event122.png"],
                                address: "305, Woof Street, DogTown, CA",
                                start_date: "23102018",
                                end_date: "23102018",
                                start_time: "113400",
                                end_time: "152000"
                              }
                       }
              categories: {
                         3: {
                                id: 3,
                                title: "tech",
                                description: "Find out what's happening in Tech Meetup groups around the world 
                                              and start meeting up with the ones near you"
                             }
                          },
  ui: {
        loading: true/false
      },
  errors: {
          login: ["Incorrect username/password combination"],
          eventform: ["Event title cannot be blank"],
          },
  session: { 
             current_user: {
                             id: 57,
                             username: "sky",
                             email: "this_is_gonna_be_tough@meetUs.com"                  
                           }
            }
}
```
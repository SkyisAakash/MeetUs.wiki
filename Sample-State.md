# Sample State for meetUs
```javascript
{ 
  entities : {
              users: {
                        1: {
                              id: 1,
                              username: "sky",
                              email: "sky@gmail.com"
                           },
                        2: {
                              id: 2,
                              username: "mark",
                              email: "mark@gmail.com"
                            }
                      },
              groups: {
                         5: {
                               id: 5,
                               title: "Social Services",
                               description: "This group is all about social services",
                               image_url:"https://s26.postimg.cc/fj2av3cfd/braden-jarvis-625463-unsplash.jpg"",
                               organizer_id: 217
                            },
                         6: {
                               id: 6,
                               title: "Health Services",
                               description: "This group is all about Health services",
                               image_url:"https://s26.postimg.cc/fj2av3cfd/braden-jarvis-663-unsplash.jpg"",
                               organizer_id: 218
                            }
                      },
              events: {
                         10: {
                                id: 10,
                                title: "Cuddle Cats",
                                description: "Cats are the best, so cuddle them",
                                organizer_id: 217,
                                group_id: 23,                                
                                image_url:"https://res.cloudinary.com/dfpqa/image/upload/v15232/hcyoham.jpg",
                                address: "205, Paws Avenue, CatTown, CA",
                                start_date: "2018-06-04",
                                end_date: "2018-06-04",
                                start_time: "2000-01-01T17:00:00.000Z",
                                end_time: "2000-01-01T18:00:00.000Z",
                                organizer_id: 217,
                                group_id: 23
                             },
                         12: {
                                id: 12,
                                title: "Cuddle Dogs",
                                description: "Dogs are the best, so cuddle them",
                                image_url: "https://res.cloudinary.com/df4s95pqa/image/upload/v152/wryoham.jpg",
                                address: "305, Woof Street, DogTown, CA",
                                start_date: "2018-05-04",
                                end_date: "2018-05-04",
                                start_time: "2000-01-01T17:00:00.000Z",
                                end_time: "2000-01-01T18:00:00.000Z",
                                organizer_id: 217,
                                group_id: 23
                              }
                       }
              groupmembers:  {
                                66: {
                                      group_id: 267, user_id: 217
                                    }
                                67: {
                                      group_id: 252, user_id: 217
                                    }
                             }
              eventmembers:  {
                                22: {
                                      event_id: 12, user_id: 217
                                    }
                             }
             }
  ui: {
          loading: {
                    indexLoading: false, detailLoading: false
                   }
          modal: "user"
      },
  errors: {
           events:[]
           group:[]
           session:[]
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
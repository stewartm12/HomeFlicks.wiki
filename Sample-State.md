```js
{
     entities: {
               users: {
                    1: {
                       id: 1,
                       email: "jacksparrow@icloud.com",
                       profileId: [10, 11]
                    },
                    2: {
                       id: 2,
                       email: "danielcooper@hotmail.com",
                       profileId: [12, 13]
                    },
                    3: {
                       id: 3,
                       email: "jasonjs@gmail.com",
                       profileId: [14, 15]
                    }
               },
               profiles: {
                         10: {
                             id: 10,
                             name: "shanto",
                             userId: 1,
                             myList: []
                         },
                         11: {
                             id: 11,
                             name: "malec",
                             userId: 1,
                             myList: []
                         },
                         12: {
                             id: 12,
                             name: "chad",
                             userId: 2,
                             myList: []
                         },
                         13: {
                             id: 13,
                             name: "faviton",
                             userId: 2,
                             myList: []
                         }, 
                         14: {
                             id: 14,
                             name: "Xtine",
                             userId: 3,
                             myList: []
                         },
                         15: {
                             id: 15,
                             name: "molly",
                             userId: 3,
                             myList: []
                         }
               },
               movies: {
                      1: {
                         id: 1,
                         title: "JUMANJI The Next Level",
                         description: "When Spencer goes back into the fantastical world of Jumanji, pals Martha, Fridge and Bethany re-enter the game to 
                                       bring him home. But the game is now broken -- and fighting back. Everything the friends know about Jumanji is about 
                                       to change, as they soon discover there's more obstacles and more danger to overcome.",
                         genreId: 21
                      },
                      2: {
                         id: 2,
                         title: "Shazam",
                         description: "We all have a superhero inside of us -- it just takes a bit of magic to bring it out. In 14-year-old Billy Batson's 
                                       case, all he needs to do is shout out one word to transform into the adult superhero Shazam. Still a kid at heart, 
                                       Shazam revels in the new version of himself by doing what any other teen would do -- have fun while testing out his 
                                       newfound powers. But he'll need to master them quickly before the evil Dr. Thaddeus Sivana can get his hands on 
                                       Shazam's magical abilities.",
                         genreId: 22
                      },
                      3: {
                         id: 3,
                         title: "#Alive",
                         description: "#Alive is a 2020 South Korean zombie film directed by Cho Il-hyung. Starring Yoo Ah-in and Park Shin-hye, it is 
                         based on the 2019 script Alone by Matt Naylor, who co-adapted his script with Cho.",
                         genreId: 23
                      }
               },
               genre: {
                      21: {
                          id: 21,
                          name: "Comedy"
                      },
                      22: {
                          id: 22, 
                          name: "horror"
                      },
                      23: {
                          id: 23,
                          name: "Adventure"
                      }
               }
     },
     ui: {
         loading: [true, false]   
     },
     errors: {
             login: ["Incorrect Username/Password"]
     },
     session: {
              currentUserId: 1,
              currentProfileId: 10
     }
}
```
```js

{   
    entities: {
        users: {
            1: {
                id: 1,
                email: "somename@hi.com"
            },
            2: {
                id: 1,
                email: "someothername@hi.com"
            }
        },
        notes: {
            2: {
                id: 2,
                title: "exercise",
                body: "run for 45 minutes" ,
                userId: 1,
                notebookId: 2
            },
            3: {
                id: 3,
                title: "cooking",
                body: "read the New York Times aticle you saved in your browser",
                userId: 2,
                notebookId: 1 
            }
        },
        noteBooks: {
            1: {
                id: 1,
                title: "regular day",
                noteId: [2, 3]

            }
        },
         tags: {
           1: {
               id: 1,
               name: "grind",
               user_id: 1
            }
        },
        tags_notes: {
             1: {
                 id: 1,
                 tag_id: 1,
                 note_id: 1
              }

         }
    },
        ui: {
            modal: true/false,
            loading: true/false
        },
        errors: {
            login: ["Incorect email or password."]
        },
        session: {currentUserId: 1}
    }

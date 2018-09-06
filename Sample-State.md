```javascript

{
   entities: {

      users: { 
         1: {
            id: 1,
            username: "brettkavanaugh",
            img_id: 1    
         }
      },

      notes: {
         1: {
            id: 1,
            title: Note,
            body: "<p>ABCDEF<span style="background-color: yellow; color: black;">GHIJKLMNOP</span></p>",
            updated_at: Wed Sept 05 2018 19:00:00 GMT-0500 (Eastern Standard Time),
            img_ids: [1,2],
            label_ids: [1,2]
         },
         2: {
            id: 2,
            title: Note,
            body: "<p>ABCDEF<span style="background-color: yellow; color: black;">GHIJKLMNOP</span></p>",
            updated_at: Wed Sept 05 2018 19:00:00 GMT-0500 (Eastern Standard Time),
            img_ids: [1,2],
            label_ids: [1,2]
         },
         3: {
            id: 3,
            title: Note,
            body: "<p>ABCDEF<span style="background-color: yellow; color: black;">GHIJKLMNOP</span></p>",
            updated_at: Wed Sept 05 2018 19:00:00 GMT-0500 (Eastern Standard Time),
            img_ids: [1,2],
            label_ids: [1,2]
         },
         4: {
            id: 4,
            title: Note,
            body: "<p>ABCDEF<span style="background-color: yellow; color: black;">GHIJKLMNOP</span></p>",
            updated_at: Wed Sept 05 2018 19:00:00 GMT-0500 (Eastern Standard Time),
            img_ids: [1,2],
            label_ids: [1,2]
         },
         5: {
            id: 5,
            title: Note,
            body: "<p>ABCDEF<span style="background-color: yellow; color: black;">GHIJKLMNOP</span></p>",
            updated_at: Wed Sept 05 2018 19:00:00 GMT-0500 (Eastern Standard Time),
            img_ids: [1,2],
            label_ids: [1,2]
         },
         6: {
            id: 6,
            title: Note,
            body: "<p>ABCDEF<span style="background-color: yellow; color: black;">GHIJKLMNOP</span></p>",
            updated_at: Wed Sept 05 2018 19:00:00 GMT-0500 (Eastern Standard Time),
            img_ids: [1,2],
            label_ids: [1,2]
         }
      },

      labels: {
         1: {
            id: 1,
            name: "cool"
         },
         2: {
            id: 2,
            name: "awesome"
         }

      labellings: {
         1: {
            id: 1,
            labelId: 1,
            noteId: 1
         },

         2: {
            id: 2,
            labelId: 1,
            noteId: 5
         },

         3: {
            id: 3,
            labelId: 2,
            noteId: 2
          },
      
         4: {
            id: 4,
            labelId: 2,
            noteId: 3
         }
      },

      images: {
         1: {
            id: 1,
            url: "jpeg.jpeg"
         },
         2: {
            id: 2,
            url: "jpeg.jpeg"
         },

      imagings: {
         1: {
            id: 1,
            imageId: 1,
            imageableId: 1,
            imageable_type: "User",
         },

         2: {
            id: 2,
            imageId: 2,
            imageableId: 1,
            imageable_type: "Note",
         }
      },

      ui: {
         saving: true/false,
         searching: true/false
      },

      session: {
         current_user: 1
      },

      errors: {
         login: ["Incorrect username/password. Please try again."],
         notes: ["Title can't be blank."],
         labels: ["Label name can't be blank."]
      }
   }
}

```
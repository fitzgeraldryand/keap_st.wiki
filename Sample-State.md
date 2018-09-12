```javascript

{
   entities: {

      users: { 
         1: {
            id: 1,
            username: "noamchomsky"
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
            name: "cool",
            note_ids: [1,2,3,5]
         },
         2: {
            id: 2,
            name: "awesome"
         }
      }

      images: {
         1: {
            id: 1,
            url: "jpeg.jpeg",
            note_ids: [1,2,3,4,5]
         },
         2: {
            id: 2,
            url: "jpeg.jpeg",
            note_ids: [1,2,3,4,5] 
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
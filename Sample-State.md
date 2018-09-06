```javascript

{
   entities: {

      users: { 
         1: {
            id: 1,
            username: "brettkavanaugh",
            img_url: "google.com"     
      }
      },

      notes: {
         1: {
            id: 1,
            title: Note,
            body: Note body,
      },

      tags: {
      },

      taggings: {
         1: {
            id: 1,
            tagId: 1,
            noteId: 1
         },

         2: {
            id: 2,
            tagId: 1,
            noteId: 5,
         },

         3: {
            id: 3,
            tagId: 2,
            noteId: 2,
          },
      
         4: {
            id: 4,
            tagId: 2,
            noteId: 3,
         }
      }
   },

   ui: {
      saving: true/false,
      
   },

   session: {
      current_user: 1
   },

   errors: {
   }
}

```
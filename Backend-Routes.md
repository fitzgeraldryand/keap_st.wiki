## HTML

`GET / StaticPagesController#root`

## API Endpoints

### `Users`

`GET /api/users` - returns the user information of displayed chirps and for the User Search feature

`POST /api/users` - sign up

### `Session`

`POST /api/session` - log in

`DELETE /api/session` - log out

### `Notes`

`GET /api/notes` - returns all notes

`GET /api/notes/:note_id` - returns note

`POST /api/notes` - creates a note

`PATCH /api/notes/:note_id` - edits a note

`DELETE /api/notes/:note_id` - removes a note

### `Labels`

`GET /api/labels` - gets all labels

`POST /api/labels` - creates a label

`DELETE /api/labels` - deletes a label

### `Labellings`

`POST /api/notes/:note_id/labels` - labels a note

`DELETE /api/notes/:note_id/labels/:label_id` - removes label from note

### `Images`

`POST /api/notes/:note_id/images` - adds image to note

`DELETE /api/notes/:note_id/images/:image_id` - removes image from note
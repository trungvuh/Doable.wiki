# Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST` `/api/users` - sign up

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `projects`
* `GET` `/api/projects` - returns search-relevant projects
* `GET` `/api/projects/:id` - returns a project
* `POST` `/api/projects` - creates a projects
* `PATCH` `/api/projects/:id` - edits a project
* `DELETE` `/api/projects/:id` - removes a project

### `comments`
* `POST` `/api/comments` - creates a comment
* `PATCH` `/api/comments/:id` - edits a comment
* `DELETE` `/api/comments/:id` - removes a comment

## Frontend Routes

* `/` - Home Page
* `/login`
* `/signup`
* `/search` - during search
* `/projects/new` - create new project
* `/projects/:projectId` - project show page
* `/projects/:projectId/edit` - edit a project

# React Component Hierarchy

## Functional Component Hierarchy
* Root
  + App
    - NavBar
    - MainBody
    - Footer

## NavBar
* NavBar
  + Components
    - `SessionButtonsContainer` + `SessionButtons`
      - State: `session`
    - `SearchProjectsContainer` + `SearchProjects`
      - State: `projects`


## Projects

* `ProjectsIndexContainer` + `ProjectsIndex`
  + Route: `/` (homepage)
  + State: `projects`
  + Components:
    - `ProjectsIndexItem`
      - State: `projects[:id]`, `ui`

* `ProjectShowContainer` + `ProjectShow`
  + Route: `/projects/:projectsId`
  + State: `projects[:id]`, `comment_ids`, `ui`
  + Components:
    - `CommentFormContainer` + `CommentForm` (to post a comment)
      - State: `errors.commentForm`
    - `ProjectsComments` (show all comments)
      - State: `comments`

## Session

* `SessionFormContainer` + `SessionForm`
  + Route: `/login` and `/signup`
  + State: `errors.login`

## Project Search

* `ProjectSearchIndexContainer` + `ProjectSearchIndex`
  + Route `/`
  + State: `ui`
  + Components:
    - `ProjectSearchIndexItem`
    - State: none (will be made with separate ajax)
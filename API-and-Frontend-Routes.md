## API Routes

### Auth routes 

- GET
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`
    - `api/auth/unauthorized`

- POST
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`

### Movie routes

- GET
    - `api/movies`
    - `api/movies/id`

### Lists routes

- GET
    - `api/lists`

- POST
    - `api/lists/new`

- PUT
    - `api/lists/:id` 

- DELETE
    - `api/lists/delete/:id`

### Reviews routes

- GET
   - `api/reviews`

- POST
    - `api/reviews/new`

- PUT
    - `api/reviews/:id` 

- DELETE
    - `api/reviews/delete/:id`



## Frontend Routes

### Users routes

- `/login` Renders a login form
- `/signup` Renders a signup form
- `/users/:id` Renders a specific user page

### Movie Routes

- `/movies` Renders all movies
- `/movies/:id` Renders a movie page 

### Lists Routes

- `/lists` Renders all lists 
- `/lists/:id` Renders a specific list page

### Review Routes

- `/movies/:id/reviews` Renders a movies reviews

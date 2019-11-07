## Page Description
This page will reflect on how the project database schema will look for each class.

### Users
1. `id`
1. `date_joined`
1. `last_logged_in`
1. `email`
1. `username`
1. `password`
    1. Note: This needs to be protected.

### Songs
1. `id`
1. `name`
1. `created_by`
    1. References Users_id
1. `collaborators`
    1. References Users_id

### Source Code
1. `id`
1. `name`
1. `created_by`
    1. References Users_id
1. `collaborators`
    1. References Users_id



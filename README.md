# Recipes
It's an APP that lets the user save their recipes and create a weekly schedule so they can plan their week.

## Features
- Manage recipes
    - Title
    - Ingredients
    - Steps. This could be expanded so that each step has a type (add ingredient, mix, put in oven, etc) and depending on the type, it could have different fields (for example, oven could have a time and temperature). Each step could also have a picture
    - Picture
    - Labels
    - Times used (via query, not counter)

- Weekly schedule
    - Mon-Sun
    - 2 recipes/day
    - Filter by labels
    - Auto fill

## Technologies
- S3 Object Storage for pictures
- Postgress for DB
- Spring Boot for backend
- Angular for frontend, with bootstrap
- OIDC Auth
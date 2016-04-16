# TASKS FOR THE NEXT WEEK:
- Crear les taules de la Base de Dades (4 entitats).
- Dissenyar pàgina principal.
- Dissenyar la pàgina d'un post on hi haurà comentaris predefinits.
- Dissenyar la pàgina per a poder fer un reply d'un comentaro.

# NOM DE RUTES
## A DISSENYAR:
- Principal: /
- Post: /submissions/id
- Reply: /comments/id/newreply (FORM)

## PER DEFECTE:
- Users: /users
- Users (new): /users/new
- Users edit: /users/id/edit

# ENTITATS DE LA BASE DE DADES

## USERS:

- name : String
- about : String
- email : String
- password : String

## SUBMISSIONS:

- title : String
- author : String
- isUrl : Boolean
- url : String
- user : User [FK]

## COMMENTS:

- author : String
- content : String
- user : User [FK]

## REPLIES

- author : String
- content : String
- user : User [FK]
- comment : Comment [FK]
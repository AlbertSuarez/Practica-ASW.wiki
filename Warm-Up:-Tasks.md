# TASKS FOR THE NEXT WEEK:
- Crear les taules de la Base de Dades (4 entitats). -> Aleix
- Dissenyar pàgina principal. -> Albert
- Dissenyar la pàgina d'un post on hi haurà comentaris predefinits. -> Víctor
- Dissenyar la pàgina per a poder fer un reply d'un comentari. -> Oriol

# NOM DE RUTES
## A DISSENYAR:
- Principal: /
- Post: /submissions/id
- Reply: /comments/id/new_reply (FORM)

## PER DEFECTE:
- Users: /users
- Users (new): /users/new
- Users edit: /users/id/edit
- Submissions : /submissions
- Submissions (new) : /submissions/new

# ENTITATS DE LA BASE DE DADES

## USERS:

- id : integer
- name : String
- about : String
- email : String
- password : String

## SUBMISSIONS:

- id : integer
- title : String
- url : String
- text : String
- user_id : integer [FK]

## COMMENTS:

- id : integer
- content : String
- submission : Submission [FK]
- user : User [FK]

## REPLIES

- id : integer
- content : String
- user : User [FK]
- comment : Comment [FK]
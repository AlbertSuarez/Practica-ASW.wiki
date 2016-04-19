# DROP TABLE

$rails console

Then just type:

ActiveRecord::Migration.drop_table(:NameTable)

#IF CONSOLE DOESN'T WORK

rake rails:update:bin

# MIGRATE --FORCE

rake db:drop # to drop database

rake db:create # to create same database

rake db:migrate # to migrate the data.

# Google authentication with RoR

https://richonrails.com/articles/google-authentication-in-ruby-on-rails

# Votes

https://github.com/ryanto/acts_as_votable

https://github.com/bouchard/thumbs_up
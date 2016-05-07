# DROP TABLE

$rails console

Then just type:

ActiveRecord::Migration.drop_table(:NameTable)

# INSERT VALUES MANUALLY

$cd db

$sqlite3

>.open development.sqlite3

>insert into users values (1,'name','about','email','pass',10,10,'provider','uid','auth',10);

>select * from users;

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

# HAL

https://github.com/mikekelly/hal_specification/wiki/Libraries
# DROP TABLE

$rails console

Then just type:

ActiveRecord::Migration.drop_table(:NameTable)

#IF CONSOLE DOESN'T WORKS

rake rails:update:bin

# MIGRATE --FORCE

rake db:drop # to drop database

rake db:create # to create same database

rake db:migrate # to migrate the data.
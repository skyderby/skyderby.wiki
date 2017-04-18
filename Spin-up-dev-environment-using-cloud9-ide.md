1. Create a fork of this repo
2. Create a new workspace on cloud9 ide using following params: 

* Public/Private - your choice
* Clone from Git or Mercurial - input your fork url here
* Template: Ruby

3. Switch to dev branch. In terminal: `git checkout dev`
4. Install dependencies. In terminal `bundle install`
5. Start database service. In terminal `sudo service postgresql start`
6.  Setup database user password. In terminal:
```   
   psql
   ubuntu=# \password postgres
   Enter new password: 
   Enter it again: 
   ubuntu=# \q
```
7. create `config/database.yml` and paste the following:
```
  development:
  adapter: postgres
  database: skyderby_development
  host: localhost
  user: postgres
  password: YOUR_PASSWORD_FROM_STEP_6
  template: template0
  encoding: utf8
test: &test
  adapter: postgresql
  database: skyderby_test
  host: localhost
  user: postgres
  password: YOUR_PASSWORD_FROM_STEP_6
  template: template0
  encoding: utf8
```
8. Load database schema. In terminal `rails db:schema:load`
9. Load reference info, such as Countries, Places, Vendors, Suits. In terminal `rails db:seed`
10. Create admin user: `rake users:create_admin`
11. Finally run server: `rails s --binding 0.0.0.0` and open Preview.
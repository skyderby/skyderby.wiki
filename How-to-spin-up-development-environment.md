### Prerequisites

1. Docker has to be installed on your computer [guide here](https://docs.docker.com/engine/installation/)
2. Docker-compose has to be installed [guide here](https://docs.docker.com/compose/install/)

### Installation

1. Pull repository
2. Create volumes by running:
  * `docker volume create --name data_pg`
  * `docker volume create --name data_redis`
3. From repository folder run `docker-compose up`. It will download required images and build app image. When it finish press `Ctrl+C` to stop.
4. Create `config/database.yml` and put following lines:
  ```
  development: &default
    adapter: postgresql
    database: <%= ENV['DB_NAME'] %>
    host:     <%= ENV['DB_HOST'] %>
    username: <%= ENV['DB_USERNAME'] %>
    password: <%= ENV['DB_PASSWORD'] %>
    encoding: utf8

  test: &test
    <<: *default
    database: <%= ENV['DB_TEST_NAME'] %>
  ```

5. Create database by running:
  * `docker-compose up -d db`
  * `docker-compose run -rm app rake db:schema:load`
6. Create admin user:
  * `docker-compose run -rm app rails c`
  * `Role.create(:admin)`
  * `u = User.create(email: 'www@example.com', password: 'example')`
  * `u.assignments.create(role: Role.first)`

### You're ready now
Start your server as `docker-compose up -d` and open your docker machine address in browser, like `http://localhost:3000`
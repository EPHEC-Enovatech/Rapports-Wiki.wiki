# Basic installation

## Prerequirements

You'll need Ruby 2.5.1 or higher and Ruby on Rails 5.2.1 or higher installed on your device.
You also need some sort of SGBD installed, for example MySQL, Postgres, MariaDB, SQlite, ...

## Installation & Configuration

First clone the repository to your device : 
```
$ git clone https://github.com/EPHEC-Enovatech/sensorygarden-api.git
```

Then inside the cloned repository, you need to change some configuration parameters. 
In `/config/database.yml` change in the development settings the username and password :
```yaml
development:
  <<: *default
  database: sensorygarden_api_development
  username: {{YOUR USERNAME}}
  password: {{YOUR PASSWORD}}
```

Following the SGBD you choosed to install you'll need to change the database adapter. 
In `/config/database.yml` change in the default section : 
```yaml
default: &default
  adapter: {{eg: pg, mysql2, sqlite3, ...}}
  encoding: utf8
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  host: localhost
```
Full list of available database adapters [here](https://www.ruby-toolbox.com/categories/SQL_Database_Adapters).

Then you need to setup the database with the command :
```
$ bundle exec rake db:setup
```

You can now start a development server with the command :
```
$ rails s
```

The API is now accessible at `localhost:3000`
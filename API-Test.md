# Testing

You can run the tests on the API yourself.

First you may want to change the database user and password in the `/config/database.yaml` file first :
```yaml
test:
  <<: *default
  database: sensorygarden_api_test
  username: {{YOUR USERNAME}}
  password: {{YOUR PASSWORD}}
```

Then run the following command :
```
$ bundle exec rake spec
```

You can find the code for the tests in `/spec/requests`

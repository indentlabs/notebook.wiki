Notebook.ai is a complex platform that's built to be somewhat modular, allowing you to set up just the features you want to use. For these setup instructions, I'll break down the setup into two separate paths:

* Minimal setup (no third-party integrations, just Notebook.ai running locally)
* Full setup (all integrations and configuration, to match https://www.notebook.ai)

# Minimal setup

1. Make sure you have Ruby installed. Make sure your Ruby version matches the version specified in [`.ruby-version`](https://github.com/indentlabs/notebook/blob/master/.ruby-version).

2. Install the necessary native libraries for your system. These are the libraries I use on Ubuntu; you may use a different package manager or have different package names on other systems.
```
sudo apt install imagemagick libmagickwand-dev libpq-dev
```

3. Clone the [`notebook`](https://github.com/indentlabs/notebook) repo
```
git clone git@github.com:indentlabs/notebook.git
```

4. Install the gems
```
bundle install
```

5. Create and prepare your database
```
rake db:create
rake db:migrate
rake billing_plans:initialize_defaults
rake data_migrations:create_default_billing_plans
rake db:seed
```

6. You can now run the server with the following command:
```
bundle exec rails server
```

# Full setup

All of the above, plus...

1. To enable background jobs, you'll want to install and make sure you're running sidekiq.
```
bundle exec sidekiq -C config/sidekiq.yml
```
This will process all queues by default. You can also see a list of all queues in [`config/sidekiq.yml`](https://github.com/indentlabs/notebook/blob/master/config/sidekiq.yml) and run specific ones with the `-q <queue_name>` flag.

2. To enable document analysis, you'll need an IBM Watson account with billing set up. Add your IBM API key to the environment variable `WATSON_API_KEY`. Billing will scale based on the number of document words analyzed.

3. To enable image uploads, you'll need an AWS account with S3 set up and configured for read/write access to a bucket. Provide your credentials via the following environment variables:
```
AWS_REGION:                 us-east-1
AWS_ACCESS_KEY_ID:          your-access-key-id-here
AWS_SECRET_ACCESS_KEY:      your-secret-access-key-here
S3_BUCKET_NAME:             your-bucket-name-here
```
You can specify alternative storage providers in [`config/storage.yml`](https://github.com/indentlabs/notebook/blob/master/config/storage.yml), but they may need some extra configuration to work as expected.

4. To enable (redis),

5. To enable email sending (password resets, collaboration invites, etc),

6. To enable Paypal payments,

7. To enable Stripe payments,

8. To enable New Relic & error reporting,

9. To enable database snapshots, recovery, and fallback,

10. To enable Slack integration,

11. To scale, I use the following architecture (set as ENV variables):
```
  WEB_CONCURRENCY=2
  RAILS_MAX_THREADS=16
  MALLOC_ARENA_MAX=2
  DB_POOL=25
  RUBY_GC_HEAP_GROWTH_FACTOR=1.03
```
TBD
# Starting a project

This describes how to join an existing Koi project by cloning a repository.

First clone the project:

```bash
> git clone git@github.com:katalyst/project-name.git
```

Accept the `.rvmrc` file by changing into the project directory:

```bash
> cd project_name

Using ~/.rvm/gems/ruby-1.9.2-p290 with gemset koi-gem
```

Install your project's gems:

```bash
> bundle
```

Copy the database.yml sample:

```bash
> cp config/database.yml.sample config/database.yml
```

Make sure the `config/database.yml` is good-to-go, and create the database:

```bash
> bundle exec rake db:create
```

Setup the database:

```bash
> rake db:setup
```

Start the server either by running Webrick:

```bash
> rails server

=> Booting WEBrick
...
```

Or by linking up Powder:

```bash
> powder link

Your application is now available at http://project-name.dev/
```

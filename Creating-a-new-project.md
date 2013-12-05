Create new project with the `koi` template:

```bash
gem install rails -v 3.2.16
rails _3.2.16_ new my_app -d mysql -m https://raw.github.com/katalyst/koi/v1.1.0/lib/templates/application/app.rb
```

If you get an SSL error you may need to download the .rb file and reference the local file eg:

```bash
> rails new project-name -d mysql -m app.rb
```

If this worked, you probably have the project up and running. In that case, change into the directory and start the server. Otherwise...

Accept the `.rvmrc` file by changing into the project directory:

```bash
> cd project_name

Using ~/.rvm/gems/ruby-1.9.2-p290 with gemset koi-gem
```

Install your project's gems:

```bash
> bundle
```

Make sure the `config/database.yml` is good-to-go, and create the database:

```bash
> rake db:create
```

Import the migrations from `koi`:

```bash
> rake koi:install:migrations

Copied migration 20120622021833_create_nav_items.koi.rb from koi
Copied migration 20120622021834_create_pages.koi.rb from koi
Copied migration 20120622021835_create_assets.koi.rb from koi
...
```

Bring the database up-to-date:

```bash
> rake db:migrate

==  CreateNavItems: migrating =================================================
-- create_table(:nav_items)
   -> 0.1110s
-- add_index(:nav_items, :url)
   -> 0.1928s
-- add_index(:nav_items, :navigable_id)
   -> 0.1584s
-- add_index(:nav_items, :navigable_type)
   -> 0.1523s
==  CreateNavItems: migrated (0.6149s) ========================================
...
```

Load in Ornament by following the instructions over at the [Ornament page](https://github.com/ketchup/ornament).

Start the server by either running Webrick:

```bash
> rails server

=> Booting WEBrick
...
```

Or linking up Powder:

```bash
> powder link

Your application is now available at http://project-name.dev/
```
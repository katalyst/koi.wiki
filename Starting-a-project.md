# Starting a project

This describes how to start a new Koi project from a cloned repository.

### First clone the project

```bash
git clone git@github.com:katalyst/app.git
```
### Accept the rvmc file

cd into the directory and accept the rmvc file

```bash
cd app
```

### Copy the database sample file

```bash
cp config/database.yml.sample config/database.yml
```

### Run bundle

```bash
bundle
```
### Create the database

```bash
rake db:create
```

### Setup the database

```bash
rake db:setup
```

### Link it up with powder

```bash
powder link
```
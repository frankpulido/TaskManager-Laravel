# THE PROJECT

# CLONING THE PROJECT AND SET UP

The project was developed in Laravel framework. First clone it :
```bash
git clone https://github.com/frankpulido/TaskManager-Laravel.git
```

Create `.env` file using `.env.example`


Then run Composer to get needed dependencies :
```bash
install composer
```

You will need the develop branch :
```bash
git fetch --all
git checkout -b develop origin/develop
```

Open mariadb and create the database, named as indicated in `.env`

The run migration and seed :
```bash
php artisan migrate --seed
```

If you are using Apache and when trying to open in browser you get a `"Failed to open stream : Permission denied"` error, run :
```bash
sudo chown -R daemon:daemon storage
sudo chown -R daemon:daemon bootstrap/cache
```
(Those 2 commands will change the directories ownership to the web server user)



# GIT FLOW

1. Initialize :
```bash
git flow init
```

2. Feature Branches

- Start a Feature:
```bash
git flow feature start <feature-name>
```
Creates and switches to a new branch `feature/<feature-name>` based on develop.

TAGGING :
We can tag the feature branch each time we recreate it, e.g. :
```bash
git flow feature start tdd
git tag tdd-v1
```

- Finish a Feature:
```bash
git flow feature finish <feature-name>
```
Merges the feature branch into develop and deletes the feature branch.

- Publish a Feature (Push to Remote):
```bash
git flow feature publish <feature-name>
```
(We WON'T use this)

- Pull a Feature (From Remote):
```bash
git flow feature pull origin <feature-name>
```
(We WON'T use this)

- DIRECTIVE :
Finish and merge a feature branch into develop before starting another to maintain a clean workflow and minimize conflicts.
Then push develop to remote

Developers cloning the repository from GitHub could see the full history (including feature branches) using this command :
```bash
git log --oneline --decorate --graph
```

3. Release Branches

- Start a Release:
```bash
git flow release start <release-version>
```
Creates release/<release-version> based on develop.

- Finish a Release:
```bash
git flow release finish <release-version>
```
Merges the release into main and develop.
Tags the release version in main.

- Publish a Release:
```bash
git flow release publish <release-version>
```

4. Hotfix Branches

- Start a Hotfix
```bash
git flow hotfix start <hotfix-name>
```
Creates `hotfix/<hotfix-name>` based on main.

- Finish a Hotfix:
```bash
git flow hotfix finish <hotfix-name>
```
Merges the hotfix into main and develop.
Tags the hotfix version in main.

5. Support Branches
```bash
git flow support start <support-name>
```
Creates `support/<support-name>` for long-term maintenance.

6. Other Useful Commands

```bash
# List All Features:
git flow feature list

# List All Releases:
git flow release list

# List All Hotfixes:
git flow hotfix list

# Delete a Local or Remote Feature:
git flow feature delete <feature-name>
```

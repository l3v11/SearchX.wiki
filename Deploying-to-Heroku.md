![Heroku](https://i.imgur.com/boSd3We.png)

> These two methods are available for deploying this bot to Heroku
- Deploying with [Workflow](https://github.com/l3v11/SearchX/wiki/Deploying-to-Heroku#deploying-with-workflow)
- Deploying with [CLI](https://github.com/l3v11/SearchX/wiki/Deploying-to-Heroku#deploying-with-cli)

## Deploying with Workflow

- Fork the [repository](https://github.com/l3v11/SearchX)
- On the forked repo, go to **Settings -> Secrets** and click on the **New repository secret** button
- Enter these vars one by one with correct value
1. `HEROKU_API_KEY`: Get the API Key from Heroku [Account Settings](https://dashboard.heroku.com/account)
2. `HEROKU_EMAIL`: Email address of your Heroku Account
3. `HEROKU_APP_NAME`: Name of your Heroku App. It must be unique on Heroku.
4. `CONFIG_ENV_URL`: Upload the **config.env** file on [GitHub Gist](https://gist.github.com). Now open the raw link of that gist and remove [commit id](https://github.com/l3v11/SearchX/wiki/Frequently-Asked-Questions#how-to-remove-commit-id-from-a-gist-raw-link) from the link. Then fill the var with that link.
- Now go to the **Actions** tab on your repo
- Select **Deploy to Heroku** from **All workflow** list
- Click on **Run workflow -> Run workflow**
- After that turn on the app dyno 
  > **Note**: Don't change variables from Heroku. If you want to change any var, do it in config.env file on your gist, after that restart the app dyno.

## Deploying with CLI

- Install [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
- Login to your heroku account
  ```
  heroku login -i
  ```
- Create a new app
  ```
  heroku apps:create APPNAME
  ```
- Add the app remote to the repo
  ```
  heroku git:remote -a APPNAME
  ```
- Change stack of the app to container
  ```
  heroku stack:set container -a APPNAME
  ```
- Add the config files
  ```
  git add -f .
  ```
- Commit new changes
  ```
  git commit -m "Add configuration"
  ```
- Push the repo to heroku
  ```
  git push heroku main --force
  ```
- Now restart the app dyno
  ```
  heroku ps:scale worker=0 -a APPNAME
  ```
  ```
  heroku ps:scale worker=1 -a APPNAME
  ```
  > **Note**: Remember to replace `APPNAME` with your app's name
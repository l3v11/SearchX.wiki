### Getting started
> This guide will cover everything for deploying the bot properly. Focus and patience are needed are as always.
- Run the below script to clone the repo
  ```
  git clone https://github.com/l3v11/SearchX
  cd SearchX
  ```
### Configuring the bot
> There are three mandatory files that are needed for the bot to run
1. [credentials.json](https://github.com/l3v11/SearchX/wiki/Getting-the-Configuration-Files#getting-the-credentialsjson-file)
2. [drive_list](https://github.com/l3v11/SearchX/wiki/Getting-the-Configuration-Files#getting-the-drive_list-file)
3. [token.json](https://github.com/l3v11/SearchX/wiki/Getting-the-Configuration-Files#getting-the-tokenjson-file)
4. [config.env](https://github.com/l3v11/SearchX/wiki/Getting-the-Configuration-Files#setting-up-the-configenv-file)

### Deploying the bot
> There are three guides available for deploying the bot
- [Deploying to Heroku](https://github.com/l3v11/SearchX/wiki/Deploying-to-Heroku) (free)
- [Deploying to Replit](https://github.com/l3v11/SearchX/wiki/Deploying-to-Replit) (free)
- [Deploying to VPS](https://github.com/l3v11/SearchX/wiki/Deploying-to-VPS) (paid)

### Searching data efficiently
> As there's a telegraph limit exists for contents, you may not get the data you were looking for. Using flags can reduce the problem most of the time. There are two flags available.
- `-f` is for searching files only
  ```
  /find -f <query>
  ```
- `-d` is for searching folders only
  ```
  /find -d <query>
  ```
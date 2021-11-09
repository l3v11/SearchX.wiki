### Getting started
> Clone the repo first
```
git clone https://github.com/l3v11/SearchX
cd SearchX
```
### Configuring the bot
- For the bot to run properly, it needs to be configured first
- There are three mandatory files
1. credentials.json
2. drive_list
3. config.env
- Follow the [Getting the Configuration Files](https://github.com/l3v11/SearchX/wiki/Getting-the-Configuration-Files) guide to configure those files

### Deploying the bot
- The bot needs to be hosted on a server
- There are two guides available for deploying the bot
1. [Deploying to Heroku](https://github.com/l3v11/SearchX/wiki/Deploying-to-Heroku) (free)
2. [Deploying to VPS](https://github.com/l3v11/SearchX/wiki/Deploying-to-VPS) (paid)

### Searching data efficiently
- As there's a telegraph limit exists for contents, you may not get the data you were looking for. Using flags can reduce the problem most of the time.
- There are two flags available for searching your query `-f` and `-d`
- `-f` is for searching files only
```
/search -f <query>
```
- `-d` is for searching folders only
```
/search -d <query>
```
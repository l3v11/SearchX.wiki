**Installing requirements**
- For Debian based distros
```
sudo apt install python3
sudo snap install docker 
```
- For Arch and it's derivatives
```
sudo pacman -S docker python
```

**Running the bot**
- Start docker daemon (skip if already running)
```
sudo dockerd
```
- Build Docker image
```
sudo docker build . -t search-bot
```
- Run the image
```
sudo docker run search-bot
```
![Docker Compose](https://quintagroup.com/cms/technology/Images/docker-compose-button.jpg)

## Deploying with Docker Compose

- Install [Docker Compose](https://docs.docker.com/compose/install/)
  ```
  sudo apt install docker-compose
  ```

- Clone the [repository](https://github.com/l3v11/SearchX)
  ```
  git clone https://github.com/l3v11/SearchX.git && cd SearchX
  ```

- Configure the bot
  ```
  cp config_sample.env config.env
  nano config.env
  ```

- Build and run the app with Compose
  ```
  sudo docker-compose up
  ```

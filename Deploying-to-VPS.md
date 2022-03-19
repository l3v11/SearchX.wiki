- Install Tmux
  ```
  sudo apt install tmux
  ```

- Clone the repo
  ```
  git clone https://github.com/l3v11/SearchX.git
  ```

- Go to SearchX directory
  ```
  cd SearchX
  ```

- Install requirements
  ```
  pip3 install --no-cache-dir -r requirements.txt
  ```

- Now create a new session in Tmux
  ```
  tmux new -s searchbot
  ```

- Start the bot
  ```
  bash start.sh
  ```

- Exit from tmux
  > Press `Ctrl` + `B` + `D` on keyboard 
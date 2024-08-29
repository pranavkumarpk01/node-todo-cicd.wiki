TASK 1 --> ON YOUR LAPTOP / TAKE U R TYM AND CHILL!

TASK 2 --> DEPLOY YOUR APPLICATION LOCALLY

TASK 3 --> DEPLOY YOUR APPLICATION ON DOCKER

TASK 4 --> HAVE A GREAT NAP BYE BYE!!

HOW TO INSTALL DOCKER --> sudo apt install docker.io

GRANT PERMISSION TO DOCKER --> sudo usermod -a -G docker $USER  // "MAKE SURE TO REBOOT U R COMP" -> sudo reboot

COMMAND TO BUILD U R DOCKER CONTAINER -> docker build . -t node-app-todo

COMMAND TO RUN U R DOCKER CONTAINER -> docker run -d --name node-app-container -p 8000:8000 node-app-todo

COMMAND TO CHECK THE EXISTING CONTAINERS -> docker ps

COMMAND TO STOP THE RUNNING CONTAINER -> docker stop {container id}

LIST OF ALL THE DOCKER COMMANDS REFER HERE -> [DOCKER COMMANDS](https://codeopolis.com/posts/25-basic-docker-commands-for-beginners/)


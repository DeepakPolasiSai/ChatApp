# Deepak Chat - MERN Chat Application
Deepak Chat is a customized real-time chat app built on the MERN stack with Socket.IO. This codebase was adapted and extended from a public template and rebranded with my configuration, structure, and metadata.


![login page](./images/snappy_login.png)

![home page](./images/snappy.png)

## Installation Guide

### Requirements
- [Nodejs](https://nodejs.org/en/download)
- [Mongodb](https://www.mongodb.com/docs/manual/administration/install-community/)

Both should be installed and make sure mongodb is running.
### Installation

#### First Method
Clone or download this repository, then rename env files from .env.example to .env
```shell
cd public
mv .env.example .env
cd ..
cd server
mv .env.example .env
cd ..
```

Now install the dependencies
```shell
cd server
yarn
cd ..
cd public
yarn
```
Start the development servers.

For Frontend.
```shell
cd public
yarn start
```
For Backend (separate terminal; ensure MongoDB is running):

```shell
cd server
yarn start
```
Done! Now open http://localhost:3000 in your browser.

#### Second Method
- This method requires Docker and Docker Compose.
- From the project root run:

```shell
docker compose build --no-cache
```
after the build is complete run the containers using the following command
```shell
docker compose up
```
Now open http://localhost:3000 in your browser.
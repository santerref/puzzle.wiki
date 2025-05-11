Here are some basic steps to get the project up and running on your computer.

The project currently use DDEV for development, so you must download it first: https://ddev.com/

## Clone repository

```bash
git clone git@github.com:santerref/puzzle.git
```

```bash
cd puzzle
```

## Start DDEV and install dependencies

```bash
ddev start
```

```bash
ddev composer install
```

```bash
ddev npm i
```

## Set environment variables

Copy the `.env.sample` and set the values to your environment (default to DDEV database):

```bash
cp .env.sample .env
```

## Link storage for public files

Files can be stored in storage/public and storage/private. To see the public files like images, you need to create a symlink.

```bash
ddev puzzle storage:link
```

## Run Vite

Run this command in the background in another terminal to run Vite in server mode:

```bash
ddev vite
````

Run this command to build assets in production:

```bash
ddev vite build
```

## Install and test Puzzle

Once Vite is running, you need to run the installer to create database tables.

Open your browser to: https://puzzle.ddev.site/install.php

Once the installation is done (blank page), you can test the page builder: https://puzzle.ddev.site/login

You can also open Puzzle with this DDEV command:

```bash
ddev launch
```

## PhpMyAdmin

If you would like to see the database structure and the data, you can run:

```bash
ddev phpmyadmin
```


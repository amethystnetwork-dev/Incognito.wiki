How to use Incognito on your own server.

You will need [Git](https://git-scm.com) installed.

## Terminal with NodeJS

You will need: [NodeJS](https://nodejs.org).

If you have not cloned the repo, do it now:

```bash
git clone https://github.com/amethystnetwork-dev/Incognito
```

Then CD into the repo

```bash
cd Incognito
```

Before we continue, make sure your are in the correct dir.

To install dependencies, run the following command. You will only need to do these once.

```bash
npm install
```

To start Incognito, run:

`npm start`

This will start Ultraviolet and serve the website on port 8080 by default

You can change the port by changing the 'PORT' environment variable.

## Docker with NodeJS

You will need: [NodeJS](https://nodejs.org) and [Docker](https://docker.com).

```bash
git clone https://github.com/amethystnetwork-dev/Incognito
```

Then CD into the repo

```bash
cd Incognito
```

Before we continue, make sure your are in the correct dir.

To create the dockerfile, run:

```bash
npm run create-dockerfile
```

And then you can start the docker container.

## Terminal with Deno

You will need: [Deno](https://deno.land).

(coming soon)
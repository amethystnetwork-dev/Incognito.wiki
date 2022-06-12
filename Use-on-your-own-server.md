How to use Incognito on your own server.

You will need: [NodeJS](https://nodejs.org) and [Git](https://git-scm.com/).

If you have not cloned the repo, do the following commands:

```bash
git clone https://github.com/IDontCodee/Incognito

cd Incognito
```
Before we continue, make sure your terminal looks somewhat like this:

`
user@computer-name:~/Incognito
`

To install dependencies, run the following commands. You will only need to do these once.

```bash
npm install

git submodule update --init --recursive
```

To start Incognito, run:

`npm start`
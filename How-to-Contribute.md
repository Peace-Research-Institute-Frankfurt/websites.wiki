## Setting up your development environment

You only need to do these steps once. If you've never worked in a version-controlled environment you might want to read [Version Control at PRIF](./Version-Control-at-PRIF) before you continue.

### Required Software

You need the following tools to work on this repository:

- [Visual Studio Code](https://code.visualstudio.com/) (latest stable)
- [Node.js](https://nodejs.org/en) + npm (18 LTS)
- [git](https://git-scm.com/) (latest)
- [Github Desktop](https://desktop.github.com/) (latest)

Forward this list to IT and have them install everything on it on your machine before you continue. All of this software is open-source and requires no licensing.

## Accessing this repo

1. Sign up for a free [Github](https://github.com/) account using your work email and let an admin know what your username is, so they can add you to [our organisation](https://github.com/Peace-Research-Institute-Frankfurt). You must [enable two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa) to join our organisation.
2. Once you’ve accepted your invitation, run `git clone https://github.com/Peace-Research-Institute-Frankfurt/websites.git` to make a local copy of this repository
3. Open the command line, navigate to the newly-created folder and run `npm install` to download and install all necessary dependencies (this might take a few minutes).

## Making changes

1. Open your project's _subfolder_ (like `/new-work`) in Visual Studio Code
2. Run `npm run start` in the built-in command line to start a live preview at `localhost:8000`.
3. Make your changes
4. Use the command line or the version control panel in Visual Studio Code to `commit` and `push` your changes to the repository. Your changes should be automatically deployed in about 60 seconds. The [deployment status](https://github.com/Peace-Research-Institute-Frankfurt/websites#deployment-status) section at the top of this page shows your project's deployment status in real time.

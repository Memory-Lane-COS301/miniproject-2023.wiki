# Introduction
This guide is an ongoing project and will be updated as needed. It can be difficult to create
a comprehensive guide that is suitable for all team members, given the varying work environments.
If you encounter any issues while following the setup steps, please do not hesitate to reach out
to the author for assistance.

# Dependencies
- Node 16
- Firebase CLI
- Java (JDK Version 11 or higher)

# Installing Dependencies
Choose the necessary steps from the following installation instructions, 
which were applied to a freshly installed version of WSL.

1. Install Node and NPM (using nvm)
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
nvm install 16
npm install -g npm
```
2. Install yarn
```sh
npm install --global yarn
```

3. Install Firebase CLI
```sh
npm install -g firebase-tools
```

4. Install Java and add `JAVA_HOME` to PATH
```sh
sudo apt install default-jre
sudo apt install default-jdk
```

# Running the app

1. Clone the repo
```sh
https://github.com/ShashinGounden/miniproject-2023
```

2. Install dependencies

```sh
cd path/to/project
yarn
```

3. Login to Firebase

This step is essential to utilize the Firebase Command Line Interface (CLI) tools.
```sh
firebase login
```

4. Set Firebase configuration
```sh
firebase use development
```

5. Run the app stack

The commands below will launch the Firebase emulators in demo mode. No actual Firebase 
resources will be used. If the application attempts to interact with a Firebase resource,
then the local emulators will be employed. The project is operated in demo mode so that
users do not need to be authenticated on the Firebase project portal prior to using the
emulators. This workflow is still in development and is likely to be revised in the near future.

Run the following commands in separate terminals:
```sh
yarn start:api:dev
firebase emulators:start --project=demo-project --only auth,firestore,functions,hosting
yarn start:app:dev
```
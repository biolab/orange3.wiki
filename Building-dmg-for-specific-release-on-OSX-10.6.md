The following instructions can be used on a machine running OSX 10.6 to build a dmg with an Orange 3 app. Before you follow the instructions, make sure you have XCode with 10.6 SDK installed.

1. Checkout Orange 3

    ```
    git clone https://github.com/biolab/orange3
    cd orange3
    ```

2. Switch to release you want to build

    `git checkout <release>`

3. Checkout the latest version of the build scripts

    `git checkout master -- scripts`

4. Build app

    `./scripts/build-osx-app.sh`

5. Create dmg

    `./scripts/create-dmg-installer.sh orange-<release>.dmg`
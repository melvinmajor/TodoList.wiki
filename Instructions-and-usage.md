# Install instructions

## Install Java 11+

1. Go to [**AdoptOpenJDK**](https://adoptopenjdk.net/)
2. Choose **OpenJDK 11 (LTS)** _or any newer version available_
3. Choose **HotSpot** JVM
4. Click on the button to access **other platforms** _(Windows, Mac and Linux)_
5. **Choose your OS** and **download** :
   1. **JRE** if you just want to be able to run our app
6. Follow the instructions to install

# Usage instructions

## Run the app

In order to run the app, start a terminal in the bin directory and use this command to launch the server :

```shell
java -jar bin/todolist-server-1.0.jar
```

Open an other terminal in the same directory and launch the CLI client :

```shell
java -jar bin/todolist-cli-1.0.jar
```

Open an other terminal in the same directory and launch the GUI client :

```shell
java -jar bin/todolist-gui-0.1.jar
```

## How to use the CLI

Here is the list of commands of the CLI and what they are able to do :

Available commands: { **help** | **list** | **add** | **exit** | **remove** | **complete** }

- **add**: Add a task
- **remove**: Remove a task
- **complete**: Complete a task
- **list**: List all tasks (sorted by due date and after by importance (High to Low))
- **help**: print a help message containing a list of all available commands and a short explanation message
- **exit**: Exit the app
# WORK IN PROGRESS
This page is unfinished and may contain out of date information. IF you have any questions, feel free to open an issue and I will try to improve the documentation.

# Global Flags
### --debug
Enables verbose console outputs with useful information about the executed steps
### --yarnTimeout
Sets the `--network-timeout` parameter for some internal yarn commands
### --config <name>
Selects a config file with the name `gah-config.<name>.json`. If no option is provided gah choses the `gah-config.json`. Configuration files are optional.

# Commands
## module init
This command starts the interactive configuration of a new module.
### Arguments and flags
**-e --entry**  -- sets whether the new module is an entry module or not
### Interaction
* **Module name**
  * The first prompt is asking for the name of the new module. The default value for this is the name entered in the package.json file if it can be found.
* **Package name**
  * The second identifier for a gah module is the package name. It has a similar meaning to the organizational scope of an npm package. The default value is again tried to be received from the package.json file
* **Overwrite**
  * If gah finds an existing module with the same name and package name as specified now, it will ask if it should overwrite the existing module or cancel the operation.
* **Assets folder**
  * The path to the assets folder containing files that should be served by the host without modification or compilation. This is typically images, JavaScript files downloaded from the internet, or other resources. This prompt is optional and can be skipped by pressing enter right away.
* **Global styles file path**
  * If a module contains an SCSS file that contains global styles, it can be specified here. The host’s styles.scss will import this file to make the styles available for the whole application
* **Public API file path**
  * The public API path should point to the file exporting all public types. For an Angular library created with the CLI, this file is called public-api.ts by default. Other modules need this file to import any classes or constants from it

## module dependency add
This command can be used to add dependencies to a gah module. Gah adds the new dependency to the `gah-module.json` file.
### Interaction

* **Select a module**
  * If the gah-module.json has multiple modules defined, the first prompt will ask the user to which module a dependency should be added.
* **Dependency path**
  * The only prompt that will always appear for this command is this one. The user has to put the path to a gah-module.json of the new dependency in here. This can be either a relative or an absolute path.
* **Select a dependency module**
  * If the gah-module.json of the new dependency defines more than one module, gah asks the user which of them to add. The user can select multiple dependencies at once.

## gah host init
With this command, new hosts can be initialized. In contrast to the gah init command for modules, this command is usually non-interactive. The results of the user inputs are saved to the `gah-host.json`.
### Interaction
* **Overwrite**
  * If there is a gah-host.json file already present in the folder the command is executed in, the user has to decide whether to overwrite it or not

## gah plugin add [plugin name]
This command can be utilized to add new plugins to a gah workspace. After the plugin has been added, the configuration that is implemented in the plugin gets triggered and the results are saved to a `gah-module.json` or a `gah-config.json`.
### Arguments and flags
**plugin name** _optional_ -- The name of the plugin that should be added in form of an npm package name.
## Interaction
* **Plugin name**
  * If you didn't specify this parameter directly, gah will ask for it interactively.



# WORK IN PROGRESS
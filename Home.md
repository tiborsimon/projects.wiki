# projects


## Use Cases

Abbreviations
- __Projects Config File__ - global configuration file located in the users home directory (```~/.prc```)
- __Projects Home__ - the directory that contains all projects' repository
- __Project Selector Window__ - terminal based GUI that provides fast project selection
- __Fuzzy Search__ - search mechanism that tries to provide the closest match result to the input keyword
- __Smart Index Selection__ - selects the first unambiguous decimal input

## UC01 - Navigating to a project from anywhere

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

User decides to work on a project, but the current path isn't the desired project's path.

### Old solution
```
cd ~/projects_home/some_project
```
For this command the User has to know what is the __Project Home__ directory, and what is destination project's directory name. Even with auto completion, it could take up several seconds.

### New solution
```
p
```
This command will bring up the __Project Selector Window__ where the User can select from the existing projects using
- __Fuzzy Search__ by starting to type the name of the project
- __Smart Index Selection__ by typing the index of the project

The __Project Selector Window__ will appear if the current path is
- outside the __Projects Home__ directory
- in the __Projects Home__ root directory

The __Projects Home__ directory's path is loaded from the __Projects Config File__ (```~/.prc```) located in the users home directory. The default path is ```~/projects```.

## UC02 - Initializing freshly cloned project

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

User wants to initialize the cloned project with the most minimal effort. It would be nice if the external library import and installation, initial compilation and test suite running can be triggered with one command.

## UC03 - Getting high level documentation about the project and the commands

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC04 - Quick overview of the available commands

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC05 - One command multiple alternatives (shortenings)

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC06 - Command dependencies

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC07 - Getting high level documentation about the project and the commands

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC08 - Global variables across all scripts

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC09 - Namespace in Projectfiles

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()

## UC10 - Customizable recursive walk order with continue and ignore option

[![UseCaseStatus](https://img.shields.io/badge/status-work_in_progress-yellow.svg)]()


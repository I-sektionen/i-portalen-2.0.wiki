# Installing the Dev. Environment
Written for OSX/Win. _If you're using a Linux Dist., you already know how to do all of this._

- [1 Dependencies](#1-dependencies)
	- [1.1 Git](#11-git)
		- [1.1 Git | OSX](#11-git--osx)
		- [1.1 Git | Windows](#11-git--windows)
	- [1.2 Node.js](#12-nodejs)
	- [1.3 Angular](#13-angular)
- [2 IDE](#2-ide)
	- [2.1 Webstorm](#21-webstorm)
- [3 Project Setup](#3-project-setup)

***

## 1 Dependencies
### 1.1 Git
Before proceeding, check to see if Git is installed by running `git --version` in your OS' terminal. If you're not greeted with a message like `git version 2.16.1.windows.4` then proceed with this section, otherwise continue with the next one.

#### 1.1 Git | OSX
~~~~
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew doctor
brew install git
~~~~
Test the installation by running `git --version`

#### 1.1 Git | Windows
1. Navigate to [https://git-scm.com/downloads](https://git-scm.com/downloads) and download the latest version.
1. Install Git according to your preferences, default settings are fine.
1. Test the installation by running `git --version`

***

### 1.2 Node.js
Navigate to [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and download the appropriate installer for your system. Make sure to download the _LTS_ version.

***

### 1.3 Angular
1. Open your terminal and run the command `npm install -g @angular/cli`
1. If on windows, add `C:\Users\*****\AppData\Roaming\npm` to your system PATH variables.

***

## 2 IDE
### 2.1 Webstorm
1. Begin by heading over to [https://www.jetbrains.com/shop/eform/students](https://www.jetbrains.com/shop/eform/students) and signing up using your LiU email adress. 
1. Once you have created your account, login and find the "Licenses" tab.
1. Click on _"Webstorm"_ and download the application.

***

## 3 Project Setup
1. Open Webstorm launcher.
1. Select `Check out from Version Control` followed by `Git`
1. Enter `https://github.com/I-sektionen/i-portalen-2.0` into the URL field.
1. Click on the login button and enter your email/password combination.
1. Hit `Clone`
1. Open the terminal by clicking on `Terminal` in the bottom left corner of the screen.
1. _CD_ into the `Client` folder and run `npm install`.


When you want to launch the server, open a new terminal window, _CD_ into the project folder `i-portalen-2.0/client` and run the command `ng serve`. Keep this terminal window open and it will recompile any changes you make to the source code and update the page. You can visit the local version of the page by navigating to `http://localhost:4200/`




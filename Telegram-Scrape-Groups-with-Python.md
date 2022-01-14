**How to scrape users in a Telegram Group with Python**

# Summary
 First, you will have to install some requisites if this is your first time installing a script, please feel free to skip some steps if you already have them. 

# Prerequisites

 ### How do you know if you have Python installed?  
 
Check if you already have Python on your computer, how do you check this? 

1.	Press the win key 

2.	Type “cmd” (Command Prompt)

3.	Press enter 

4.	In cmd type “python  --version” without the quotation mark.

If you have installed it, it will tell you the version number, if not no worries follow these steps to install it 

## Install Python

1.	Go to https://www.python.org/downloads/

2.	Click the yellow button to download Python. 

3.	Run the Python installer

4.	Make sure to select the “Add Python 3.10 to PATH” checkbox. If you have more users on the computer, also click “Install launcher for all users” 

5.	Select Install Now

6.	Wait for the complete installation 

It will prompt to disable the path length limit, this will allow Python to bypass the 260-character MAX_PATH limit, you can choose this option. The Disable path length limit option will not affect any other system settings. 

**To verify that you have installed python successfully follow the first steps mentioned here [How do you know if you have Python installed?](https://github.com/Ixba85/Technical-Writing-portfolio/wiki/Telegram-Scrape-Groups-with-Python#do-you-have-python).**


## You will need a code editor. 

Python has a code editor called; IDLE (Integrated Development and Learning Environment) is 100% python, you can use it to run the code, but there are other code editors. For this example, we will be using Visual Studio Code. 

### How to download the installation of the Visual Studio Code?

1.	Go to https://visualstudio.microsoft.com/downloads/

2.	Select your platform.

3.	Run the installer

4.	Accept the agreement and click on next

5.	Create a desktop icon if you want to access it from your desktop

6.	Click Install

7.	After completed, click finish

### Now we will need some extensions for Python, this will make the coding easier. 

1.	After finishing on the left click “Extensions” or (Ctrl + Shift + X)

2.	Search the following extensions: 

* Python
* Phylance
* Code Spell Checker 

Just click install for each Extension and you'll be all set. 

## Last prerequisite "Git"

### What is Git?  

Git is a tool for Devs that will help you with code management. It is a free and open-source version control system used to handle small to very large projects efficiently. 

### Installing Git

1.	Go to https://git-scm.com/downloads.

2.	Click Windows/macOS/Linux depending on your Operating System.

3.	Run the installer. 

4.	Accept the License, click next. 

5.	Choose a location on your computer, click next.

6.	Component selections will show up, leave defaults, click next.

7.	Choose if you want a start menu folder, click next.

8.	If you like choose a code editor of your preference, you can select Notepad++

9.	Next will allow you to choose a different name for your branch, leave it as “Let Git decide”

10.	It will let you choose the PATH environment, choose “recommend”.

11.	The next steps leave them as default, click next. 

12.	And finish.  


# Telegram

Now that you have python and install everything from above, you will need some information from Telegram. The bot will ask you to get the **API and HASH ID**, from your Telegram account. These are the steps to get them. 

## Telegram API and HASH ID, Do these steps on your computer. 

1.	Sign up for Telegram if you are not a User.

2.	Go to https://telegram.org/

3.	Login with your cellphone number in this format (+ country code) all together 

4.	After clicking next it will send you a code that begins with “Web login code.” 

5.	Use the code to Sign in

6.	Select API Development tools and fill out the form

7.	Create a new App with your desired name and description

8.	Then click “Create Application” 

9.	It will give you API and HASH, save them you will need them for the code.


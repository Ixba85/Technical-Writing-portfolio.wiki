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

## Telegram API and HASH ID

### How do I get them? 

1.	Sign up for Telegram if you are not a User.

2.	Go to https://telegram.org/

3.	Login with your cellphone number in this format (+ country code) all together 

4.	After clicking next it will send you a code that begins with “Web login code.” 

5.	Use the code to Sign in

6.	Select API Development tools and fill out the form

7.	Create a new App with your desired name and description

8.	Then click “Create Application” 

9.	It will give you API and HASH, save them you will need them for the code.

# The Telegram Bot 

Now the fun part, thanks to redianmarku, who provided the code. I follow his code and inspire me to do this. To download the script go to his Github. 

### Where is the code? 

1.	Go to https://github.com/redianmarku/telegram-dm-bot

2.	 Click the Green Button “Code” 

3.	There are 3 options, you can download Zip or use Git to download it 

1.	Copy the link to the repository 

2.	On your Keyboard click the windows key 

3.	Type “cmd” 

4.	Then type “cd Desktop”

5.	Type “git clone https://github.com/redianmarku/telegram-dm-bot.git”

6.	Then you will have the folder in your Desktop 

## How do I get the users? 

1.	Open Visual Studio code. 

2.	Click “File”.

3.	Open the Folder (telegram-dm-bot.git) and choose the desktop folder that you created.

4.	Now you will see 3 files.

5.	Now open the terminal window.

6.	Click terminal > new terminal. 

7.	Now type: “python setup.py -i”.

8.	Then press “n” for no and “enter”.

9.	This will install the requirements for the bot. 

10.	Run the command “python setup.py -c”.

### Here it will ask you now for the **API and HASH ID**

11.	It will ask for the API code of telegram, paste it > enter. 

12.	It will ask now for the HASH, paste it > enter. 

13.	Now type your phone number with + country code.

### Setup Complete, now we will run the Scraper for the groups.
 
Type “cls”, if you like to clear the terminal. Then follow these steps to get the users:

1.	In the terminal window type “python scraper.py” press enter.

2.	It will ask for a Telegram code, check your telegram you will find the message code there.

3.	Paste the code and press “enter”.

4.	It will give you the option now to choose a group from your telegram. So you will have to be a member of the group. 

5.	Choose the number to the left of the group and click “enter”.

6.	It will scrape the group and create a file in the same folder named “members.csv”.

# Summary 

You are done! Now you will have all the users in that member list. You can do this to all the groups that you like, you don't have to repeat all the steps to get the user you can start with [How do I get the users?](https://github.com/Ixba85/Technical-Writing-portfolio/wiki/Telegram-Scrape-Groups-with-Python#how-do-i-get-the-users)




# Disclaimer

This manual was made for educational purposes and proof of concepts. I'm not accountable for any unlawful, unprecedented action and any violation of ToS administered by a third party.

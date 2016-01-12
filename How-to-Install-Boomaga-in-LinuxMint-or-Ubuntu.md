I'm a total newbie to Linux who finds Boomaga to be an indispensable utility on a Linux system. (It is a good alternative to Fineprint that I used for many years on Microsoft Windows systems.) I use Linux Mint (Cinnamon Edition) so the install instructions given here are how to install to a Linux Mint system. That said, the instructions given should still be usable for your system – you just have to use the equivalent install procedures available in your Linux distro. There is crucial information given at the end of these instructions for setting up Boomaga so you can control duplex (double-sided) or simplex (single-sided) printing with a simple mouse-click from within the Boomaga GUI window. Whatever method you use to install Boomaga please read those crucial instructions at the end of the document.

## To Install if Boomaga is Included in Your Distro's Official Repositories
Open your Software Manager (installer). Search for Boomaga. Click to install it.


## To Install if Boomaga it is Not Included in Your Distro's Official Repositories
There are two methods to do the install. Both methods require adding a "PPA" (Personal Package Archive) for Boomaga to your system.

### Method 1 – Install via the Terminal
This is the quickest and easiest way to install. Open a terminal and do the following steps entering the commands as shown and hitting the `[Enter]` key after each command. (As you step through this the terminal will ask for your password and for confirmation that you want to approve an action. Enter your password as requested (your password does not get displayed as you type it), remember to hit the `[Enter]` key once the password is entered. When specifically asked to confirm an action follow the instructions given by the terminal. For some actions you will be asked to press the `[Y]` key to confirm – remember to hit the `[Enter]` key after pressing `[Y]`.)

```
#(1) To add Boomaga to your system as a PPA:
sudo add-apt-repository ppa:boomaga

#(2) To get Boomaga registered inside your Software Manager as an installable option:
sudo apt-get update

#(3) To install Boomaga to the system. (Give this time it takes a while to do the install.):
sudo apt-get install boomaga
```
Boomaga is now installed. Please now read the important notes below.

### Method 2 – Install via System GUI's
This method is for people that want to the avoid using the terminal. Do the following steps:

1.  First we need to add the Boomaga PPA to the system. Click on **Menu > Administration > Software Sources**. In the "Software Sources" window that opens click on the button "PPAs". Now click on the "Add a new PPA…" button. In the dialogue that opens delete any text that is already there and enter the phrase ppa:boomaga then click OK.  If an information dialogue opens read it then click OK to dismiss the dialogue. Now check that the Boomaga entries in the Software Sources window are enabled (have a cross in the box next to them). If they are not enabled, enable them (put a cross in the boxes). Now click on the button "Update the cache" (doing this will have Boomaga added to the list of software you can install from "Software Manager"). Once the cache is updated, close the Software Sources window.

2. Now we need to install Boomaga. Click on **Menu > Administration > Software Manager**. The Software Manager window will open. In the search box type boomaga and hit the `[Enter]` key. There should now be a list of Boomaga components that can be installed. Most likely what will be shown is boomaga and boomaga:i386 If you are on a 64-bit system double-click boomaga (if you are on a 32-bit system double-click boomaga:i386). You will be taken to the install dialogue – when there click on the "Install" button and Boomaga will be installed (it takes some time to install so be patient). Once installed close the Software Manager window.

Please now read the [[Things To Do After Installing Boomaga]].

---

##One Last Point
If you find Boomaga as useful as I do then it is likely that other Linux users would also find it useful. Tell other Linux users about Boomaga, let them know it exists. And if Boomaga is not in the official repository of your Linux distro please make a request to your distro managers to have it included.

***
By [RadicalRadish](https://github.com/RadicalRadish)

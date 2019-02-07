Welcome to the PieHelper wiki!

How to install :   

- sudo bash or switch user to root (su - root)

- apt-get install git (Ubuntu/Noobs/Raspbian)/ pacman -S git (Archlinux)  

- su - **user** or login as/su to **user**

- cd **location**

- git clone https://github.com/dkeppens/PieHelper.git 

  (A subdirectory called 'PieHelper' will be automatically created by git)

How to configure :     

- sudo bash or login as/su to root

- cd **location**/PieHelper/scripts

- Then either **A** if you wish to configure the OS with PieHelper

     OR
 
- **B** if you already configured the OS using raspi-config or some other method

        You will need the following info when configuring the OS:
                 
              * locale name
              * Timezone identifier
              * keyboard layout name
              * The hostname to use for the system
**A**) 
   - ./confoper_ph.sh -p all -i (system will reboot after OS configuration has run)
   - login as **user**
   - cd **location**/PieHelper/scripts
   - ./confpieh_ph.sh -c (system will reboot into the PieHelper menu after initial configuration ends)

OR

**B**) 
   - apt-get install ksh (Ubuntu/Noobs/Raspbian)/ pacman -S ksh (Archlinux)
   - su - **user**
   - cd **location**/PieHelper/scripts
   - ./confpieh_ph.sh -c (system will reboot into the PieHelper menu after initial configuration ends)

You can always run/re-run OS configuration after confpieh_ph.sh ended as well from the PieHelper menu or using the cli tool
 
***  
 
Where  
- **location** is the path where you want to install PieHelper. 
  
   A subdirectory called 'PieHelper' will be automatically created by git
- **user** is the account you want to run PieHelper with 

  This account can be root or an account with full sudo rights  

Welcome to the PieHelper wiki!

How to install :   

- sudo bash or login as root

- apt-get install git (Ubuntu/Noobs/Raspbian)/ pacman -S git (Archlinux)  

- su - **user** or login as **user**

- cd **location**

- git clone https://github.com/dkeppens/PieHelper.git 

How to configure :     

- sudo bash or login as root

- cd **location**/PieHelper/scripts

- Then either **A** if you wish to configure the OS with PieHelper

     OR
 
- **B** if you already configured the OS using raspi-config or some other method

**A**) 
   - ./confoper_ph.sh -p all -i (system will reboot after OS configuration has run)
   - su - **user** or login as **user**
   - cd **location**/PieHelper/scripts
   - ./confpieh_ph.sh -c (system will reboot after initial PieHelper configuration ends)

OR

**B**) 
   - apt-get install ksh (Ubuntu/Noobs/Raspbian)/ pacman -S ksh (Archlinux)
   - su - **user** or login as **user**   
   - cd **location**/PieHelper/scripts
   - ./confpieh_ph.sh -c (system will reboot after initial PieHelper configuration ends)

You can always run/re-run OS configuration after confpieh_ph.sh ended as well from the PieHelper menu or using the cli tool
 
***  
 
Where  
- **location** is the path where you want to install PieHelper 
- **user** is the account you want to run PieHelper with 

  This account can be root or an account with full sudo rights  

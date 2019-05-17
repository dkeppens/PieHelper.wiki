Welcome to the PieHelper Wiki!

***
Important :

  * This guide assumes the hardware installation of the RaspBerry is already done and that an OS supported by PieHelper is already installed on the SD card

       - If not, guides for performing both of these tasks first, can be found online
       - For more information on supported Operating Systems for PieHelper, please check the 'README.md' file

  * _Italic print_ represents commands to type on the command line

            -> To do so from another networked system, use an application such as 'ssh' 
             ('putty' if on a Windows system) to connect
                OR
            -> If local on the RaspBerry, just launch a terminal application for that
  * **location** should always be replaced with the pathname (the full directory path) where you want to install PieHelper. 
  * **user** should always be replaced with the account you want to use to run PieHelper 

      - This account can be 'root' or any other account with full sudo rights
      - The account preconfigured by default on the system normally always has full sudo rights
        
            -> For Ubuntu, Noobs and Raspbian distros that account is : 'pi'
                OR
            -> For Archlinux : 'alarm'
      - For more information on 'sudo' : _man sudo_  
  * If you plan to use PieHelper to also configure the OS, you'll need to know the following information before you start :

      - The name of the locale you want to use on the system
      - The name of the timezone identifier you want to use on the system
      - The name of the keyboard layout you want to use on the system
      - The hostname you want to use for the system

***

How to install :   

  * If you have sudo rights : _sudo bash_
   
      OR
   
    If you are root : Skip this step

  * For Ubuntu, Noobs and Raspbian distros : _apt-get install git_

      OR

    For ArchLinux : _pacman -S git_

  * _su - **user**_ (Skip this step if you want to run PieHelper as 'root')
  * _cd **location**_
  * _git clone https://github.com/dkeppens/PieHelper.git_ 
    
    (A subdirectory called 'PieHelper' containing everything will be automatically created)

***

How to configure :     

  * If you have sudo rights : _sudo bash_

      OR

    If you are root : skip this step

  * _cd **location**/PieHelper/scripts_
  * If you have already configured the OS using other tools (i.e. raspi-config,...) or are planning to do so :

       -  For Ubuntu, Noobs and Raspbian distros : _apt-get install ksh_ 

             OR

          For Archlinux : _pacman -S ksh_

       - _su - **user**_ (Skip this step if you want to run PieHelper as 'root')
       - _cd **location**/PieHelper/scripts_
       - _./confpieh_ph.sh -c_

         (The system will reboot into the PieHelper menu after initial configuration ends)

         (That's it. You're done !)

      OR

  * If you want to use PieHelper to configure the OS :

       - If you want to keep using the PI's default user account :

            * _./confoper_ph.sh -p all -i_

              (When prompted for which user to create, enter the system's default user (see info about default users in introduction above))

              (The system will reboot after OS configuration ends)

            * login as **user** when the system is back online
            * _cd **location**/PieHelper/scripts_
            * _./confpieh_ph.sh -c_

              (The system will reboot into the PieHelper menu after initial configuration ends)

              (That's it. You're done !)

           OR

       - If you plan to remove the PI's default user account and add at least one new account :

            * _./confoper_ph.sh -p user -i_

              (When prompted, enter the new user account you wish to create)

            * _logout_ OR _exit_ OR _init 6_
            * login as the newly created user account when the login prompt appears
            * _sudo bash_
            * _cd **location**/PieHelper/scripts_
            * _./confoper_ph.sh -p all -i_

              (When prompted for which user to create, reenter the same account you just created or create a second one if desired)

              (The system will reboot after OS configuration ends)

            * login as **user** when the system is back online
            * _cd **location**/PieHelper/scripts_
            * _./confpieh_ph.sh -c_

              (The system will reboot into the PieHelper menu after initial configuration ends)

              (That's it. You're done !)

***

Additional remarks :

  * You can always run/rerun OS configuration after 'confpieh_ph.sh' ends from either :

       - The PieHelper menu

          OR

       - By running  _**location**/confoper_ph.sh -p all_  as 'root' from the command line

  * _man confoper_ph.sh_ for more information on other options available for 'confoper_ph.sh'
 
***  
 
# ISO Install Guide
Coming soon

# Extremely Details guide
## Obtaining NixOS
1. Download NixOS 
2. Burn NixOS to a CD/DVD or USB Drive
## Prepare your system for installation
3. Prepare your second computer for installation

:warning: `This will wipe all the data off your old computer if done incorrectly so take caution. If your only want this old computer to be used for retro systems then your good to go. If not then follow NixOS installation videos called duel booting.`

4. Launch your installation media in the old computer
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/eec3b476-d2f9-47d7-b22f-08d8aea0a588)
5. Choose your location
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/54383ed2-8e28-438b-96b1-079c88ca1039)
6. Set up your keyboard
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/f1c3cecc-4c8d-4861-9c2e-76399f0ecebb)
7. Set up your main account.
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/f29de125-73bc-413a-979c-10dc045d486f)
8. Setup your Desktop Environment as **Xfce**
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/22b6d40e-1951-483c-9b58-c2f93e12d80d)
9. Allow unfree software
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/44597b1f-17e7-4ab7-94dd-158826c43b48)
10. Erase disk - This is up to you though. You can partition it all you like but we have not tested it.
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/da229f2d-4bfa-458f-84c9-22175a2c1449)
11. Confirm installation
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/b2922d4b-32b9-44fe-9395-722dbdfe41ac)
12. Installation will begin. Take note that 46% take anywhere from 5 - 30 minutes to complete.
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/f498e550-91d2-4c19-a660-d04787f688fd)
13. Reboot your system once the installation has completed. Remember to remove your installation media before the system posts
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/dda827ee-6c0f-4582-9418-18473366fe08)
## Log into NixOS
14. Select your username and type in your password you setup during installation.
15. Once one the desktop open the terminal.
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/e0bc9b6d-4934-43b9-8e85-152bda81213c)
## Setup Git to download NixOS-86Box
16. Type nix-shell -p git
```
nix-shell -p git
```
This will allow you to download the github files
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/20d8c42d-156d-42a8-acd8-78224d82c17f)
17. Download the git files by typing
```
git clone https://github.com/GeekCafe-XYZ/nixos-86box
```
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/430f5d34-c9e5-4ec4-9a6e-0a5b9c76fc85)
## Start Setup
18. CD into nixos-86box (enter the folder)
```
cd nixos-86box
```
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/99c83a44-b1fd-46ee-9130-f6060d758f15)
19. Type install.sh to start the installation setup for NixOS-86box 
```
./install.sh
```
20. Enter your password to start the installation
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/7972aed2-2fb9-4116-a6a6-7a4b1bb9446b)
## Flatpak Account
21. Select user win98 and enter the password `win98`
![image](https://github.com/GeekCafe-XYZ/nixos-86box/assets/61923195/f78eb608-1f07-47cb-93bb-e3e386f73867)

**the system will restart in one minute.**
This is were the installation script has a issue that I will fix. To make the installation as easy as possible the script should create a few directories in the win98 user home folder. Making it easier for you to organize content. It will also install the 86box software and auto launch it upon login.
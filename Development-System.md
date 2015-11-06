For all the development work I do on the front end food project I use a laptop with Ubuntu 14.04 LTS as operating system.

All tweaks, tips and tricks that make my life nicer and easier on my Linux system will be collected on this wiki page. This will include new keyboard shortcuts I discover while using Ubuntu, very handy command line tools I come across, ...  
I will try to keep track of all general Linux/Ubuntu stuff that could come in handy in the future. This way I can come back over here to find out how for instance I installed the solarized colour set in my terminal or what keyboard shortcut to use to maximize a window.

## Shortcuts
* `CTRL + ALT + T`: open terminal
* `CTRL + SHIFT + T`: open terminal tab
* `CTRL + SUPER + UP`: maximize window
* `CTRL + SUPER + DOWN`: restore window
* `CTRL + SUPER + LEFT`: maximize window left
* `CTRL + SUPER + RIGHT`: maximize window right
* `CTRL + SUPER + D`: show desktop

## Solarized
One of the first things I changed on my machine is the colour set used in the terminal. The standard colour set isn't that bad but I like the [Solarized colour set](http://ethanschoonover.com/solarized) developed by Ethan Schoonovers. I mainly use the Solarized dark colour set, so the instructions below will be to install this colour set.

### Terminal
#### Colour Set
The code and the elaborate instructions to set the colour set of the terminal to the Solarized colour set can be found [here](https://github.com/Anthony25/gnome-terminal-colors-solarized). In short this is what you need to do:

1. Create a new terminal profile  
`Terminal window -> Edit -> Profiles.. -> New (name:solarized-dark) -> close`
2. Set new terminal profile as default  
`Terminal window -> Edit -> Profiles.. -> Profile used when launching a new terminal: solarized-dark -> close`
3. Clone the git repository containing the install scripts  
`git clone https://github.com/Anthony25/gnome-terminal-colors-solarized`
4. Run the installation script  
`./gnome-terminal-colors-solarized/install.sh`
5. Select the colour scheme and the terminal profile you want to adapt  
`1. dark, 2. solarized-dark, YES`
6. Remove the cloned git repository  
`rm -rf gnome-terminal-colors-solarized/`

#### Directory Listings
Setting the colour set of the terminal alone isn't enough, to get nicely coloured directory listings [some extra configuration](https://github.com/seebi/dircolors-solarized) needs to be done.

1. Clone the git repository containing the directory colours database file  
`git clone https://github.com/seebi/dircolors-solarized`
2. Move the directory colours database file to `~/.dircolors`  
`mv dircolors-solarized/dircolors.ansi-dark ~/.dircolors`
3. Remove the cloned git repository  
`rm -rf dircolors-solarized/`
4. Disable bold text  
`Terminal -> Edit -> Profiles.. -> Edit solarized-dark -> Uncheck 'allow bold text'`

A statement in `~/.bashrc` on Ubuntu 14.04 will use the file to set the directory listing colours

### Editors
On the [Solarized homepage](http://ethanschoonover.com/solarized) an overview of a bunch of editors and IDEs supporting the Solarized colour set are listed.
#### vim
Vim is a command line tool I tend to use to quickly view or edit a file. Having the Solarized colour set in vim not only makes it just nicer for the eyes, but also makes the structure and syntax in a file clearer. The installation instructions can be found [here](http://ethanschoonover.com/solarized/vim-colors-solarized). In short this is what you have to do:

1. Clone the git repository containing the colour set for vim  
`git clone https://github.com/altercation/vim-colors-solarized`
2. Move `solarized.vim` to your vim colors  
`mv vim-colors-solarized/colors/solarized.vim ~/.vim/colors`
3. Remove the cloned git repository  
`rm -rf vim-colors-solarized/`


## f.lux
[f.lux](https://justgetflux.com/) is handy application that adapts your screen brightness depending on the time of day, warm at night and like sunlight during the day.

1. Add the repository containing f.lux to apt-get  
`sudo add-apt-repository ppa:kilian/f.lux`
2. Update apt-get  
`sudo apt-get update`
3. Install f.lux gui  
`sudo apt-get install fluxgui`
4. Run f.lux the first time and configure your longitude and latitude and your preferred nighttime colour temperature and you're all set.  

There's a open [issue](https://github.com/Kilian/f.lux-indicator-applet/issues/33) that prevents you from opening the preferences page on certain systems. It can be solved by overwriting the f.lux binary manually.

1. Download the binary from [justgetflux](http://justgetflux.com/linux.html)
2. Unpack it  
`tar -xvf xflux64.tgz`
3. Remove the original binary  
`sudo rm /usr/bin/xflux`
4. Replace it by the new binary  
`sudo mv xflux /usr/bin`
5. Set the correct permissions for the f.lux binary  
`sudo chmod 755 /usr/bin/xflux`  
`sudo chown root:root /usr/bin/xflux`


## Troubleshooting
Sometimes after installing or updating Ubuntu, it doesn't want to boot anymore. When trying to boot in recovery mode, error messages mentioning several mounts failed appear. This is caused by some faulty GRUB configurations. To be able to boot press `e` in the startup menu and adapt all lines containing

	linux ${dir}/${name} root=${root} loop=${loop} ro ${args} (read-only)  
to  

	linux ${dir}/${name} root=${root} loop=${loop} rw ${args}` (read-write)
 Then press `CTRL + X` to continue booting. To avoid having to do this every time Ubuntu boots do the same changes in `/etc/grub.d/10_lupin`. Do `sudo update-grub` to persist these changes.

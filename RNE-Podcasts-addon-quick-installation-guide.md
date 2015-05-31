This guide tries to explain how to install and configure the RNE Podcasts add-on for Kodi.

### Installing Kodi.

First of all, we have to get installed and configured the Kodi software.

It can be directly downloaded and installed from the original web page at [Kodi Download page](http://kodi.tv/download/), or if you have a Raspberry Pi, you can install a custom Kodi image as [OpenELEC](http://openelec.tv/), or [OSMC](https://osmc.tv/). Depending of the system selected, you will have to follow the installation steps described in the corresponding installation guide for each one, but in general terms, is as much straight forward as with any other software application.

Once Kodi is installed in your system, you can proceed with the quick configuration start, to customize Kodi according to your preferences. The starting point to do so is the [Kodi WIKI](http://kodi.wiki/view/Main_Page), where you can find all the documentation and guides. Besides of that you can find other guides and howtos from the web, as [This guide of  MakeUseOf](http://www.makeuseof.com/tag/xbmc-full-html/) that I find it very complete, or the much more deep techy howto from [YouAreSuchAGeek](http://youresuchageek.blogspot.fr/2012/06/xbmc-install-and-config-howto-for-linux.html), probably consulted in case of hardware configurations.

However, the most important steps here (from the add-on point of view) are to configure the internet connection parameters (if you are using an standalone dedicated equipment with a custom embeded Kodi system image for it, as such of OpenELEC), and the internationalization settings (from System->Settings->Appearance->International), from where you can setup among others, the system language, and the timezone and country.

![Image 1. International Settings](images/rne_international_settings_1.png)

After install and setup the Kodi configuration (no more than 10-15m), we can proceed with the add-on installation from the official repositories.

### Installing the RNE Podcasts add-on.

Once the Kodi application is installed and configured, the add-on installation is very straight forward.

From the main menu, go to the Music->Add-ons option.
 
![Image 2. Music->Add-ons selection](images/rne_audio_add-ons_2.png)

As you probably have nothing installed yet, you will see just the option **Get More...** That's the option we are going to use.

![Image 3. Music->Add-ons Get More option](images/rne_audio_add-ons_3.png)

If you click over this only option, you will enter into the list of the wonderful world of Kodi official audio add-ons available (around 62 music add-ons, more than 700 in all the categories). Among all these you will choose the RNE Podcasts add-on, as showed in the following picture (please, do feel free to look around and play with all of them they call you, as the add-ons are the most valuable features of this wonderful application).

![Image 4. Music->Add-ons->Get More->RNE Podcasts](images/rne_audio_add-ons_install_4.png)

Once selected the RNE Podcasts add-on, a new window will pop up with the add-on Add-on Information. This Add-on Information window will allow us to install, and afterwords configure the add-on.

![Image 5. RNE Podcasts Add-on Information window](images/rne_audio_add-ons_info_and_install_5.png)

We select the Install option, and after a short while, Kodi will start the installation process of the RNE Podcasts add-on, downloading and installing it into the local system automatically. The whole process will take just a few seconds, after those you will see the add-on installed and activated.

![Image 6. RNE Podcasts Add-on installation completed](images/rne_audio_add-ons_install_completed_6.png)

Now it's time to configure our add-on. Let's select again the add-on to get into the Add-on Information window, and from there, select the **Configure** option. You will see something like showed in the following image:

![Image 7. RNE Podcasts Add-on default settings window](images/rne_audio_add-ons_default_settings_7.png)

Note: please, beware that all the settings options are localized into the system language selected from the International Settings menu (see Image 1). At the time of this writing, only four languages are localized for this add-on (defaulted to English): English, French, German and Spanish. As in the example above we selected Spanish as the system language, all the add-on messages appear in spanish, including the add-on setting options.

The **Filter** option allows you to toggle between list only the programmes currently on emission (the default option), or all the programmes from the podcasts archive.

The **Debug** option is for troubleshooting and issues report only, and by default is disabled, because it isn't necessary under normal working conditions.

Now, it's time to use the add-on for the first time :-)

If we go back up to the main menu and then select again the Music->Add-ons, you will see now that the add-on appears into the add-ons list, as you can see on the following image:

![Image 8. RNE Podcasts Music->Add-on menu](images/rne_audio_add-ons_first_run_8.png)

Now, if we select the RNE Podcasts add-on, it will show the main add-on menu allowing to navigate through the programmes in several ways, according to the desired criteria.
 
![Image 9. RNE Podcasts add-on main menu](images/rne_audio_add-ons_main_menu_9.png)

For instance, selecting the **Podcasts por cadena** option, it will allow you to navigate through the radio channels.

![Image 10. RNE Podcasts channel list](images/rne_audio_add-ons_channel_list_10.png)

And now, selecting a radio channel, it will show the program list for that channel in alphabetical order, along with the genre and the date of the last emission for each one.

![Image 11. RNE Podcasts program list](images/rne_audio_add-ons_program_list_11.png)

Selecting any program it will show the emission list ordered by most recent date, along with its date of emission and duration, in a comfortable podcasts list.

![Image 12. RNE Podcasts emission list](images/rne_audio_add-ons_emission_list_12.png)

Navigating through the emissions, we can see all the information regarding any of them by pressing the **i** key from the keyboard (or the **info** key from the remote control). 

![Image 13. RNE Podcasts emission info](images/rne_audio_add-ons_emission_info_13.png)

Selecting any emission will start to play the podcast, and at the same time will include all the emissions listed into an dynamically generated playlist, so you can continue listening the following emissions one by one up to the end of the current list.

![Image 14. RNE Podcasts emission play](images/rne_audio_add-ons_emission_play_14.png)

Another useful feature is the context menu, by pressing the **c** key from the keyboard (or the **guide** key from the remote control) over the selected emission. That opens the context menu, allowing extra options to the emission, as to add the current emission to the favorites list, or just to configure the add-on to toggle the option settings.

![Image 15. RNE Podcasts context menu](images/rne_audio_add-ons_context_menu_15.png)

Once the emission (and thus the playlist) is under reproduction, you can navigate around the Kodi menu options, as with any other add-on.

These are some of the additional reproduction options, showing the info corresponding to the current emission:

![Image 16. Kodi main menu during RNE Podcasts reproduction](images/rne_audio_add-ons_main_menu_reproduction_16.png)

![Image 17. Kodi OSD info option during RNE Podcasts reproduction, showing the next emission from the playlist](images/rne_audio_add-ons_OSD_info_17.png)

![Image 18. Kodi OSD menu during RNE Podcasts reproduction](images/rne_audio_add-ons_OSD_menu_18.png)

One of the amazing features of Kodi is that the add-ons installed are automatically updated from the official repositories as soon as new releases are available and our Kodi is connected to the internet. This is valid as well for the RNE Podcasts add-on, so no more manually downloads nor configurations are required to keep the installed add-on updated and running as the first day.

For any error or issue reported about the RNE Podcasts add-on, please follow the instructions described into the Kodi forum thread opened for this add-on [Forum thread suport](http://forum.xbmc.org/showthread.php?tid=224126).

Further information about RNE Podcasts add-on can be found under the Kodi add-ons website [entry](http://addons.kodi.tv/show/plugin.audio.rne/).

Enjoy it!

Jose Antonio Montes (jamontes).
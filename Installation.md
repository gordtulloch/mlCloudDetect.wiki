## Installation in Python
To install and run mlCloudDetect in Python, create a Python virtual environment (to avoid various package conflicts) and run the application from a terminal window.

The following instructions are for Ubuntu. You may need to adjust the package names for other Linux distributions. 

    sudo add-apt-repository ppa:deadsnakes/ppa
    sudo apt --assume-yes install python3.10 python3.10-venv 
    git clone https://github.com/gordtulloch/mlCloudDetect.git
    cd mlCloudDetect
    python3.10 -m venv .venv 
    source .venv/bin/activate
    pip3 install -r requirements.txt
    python3 mlCloudDetect.py

You need to get a jpg named latest.jpg from your allsky software into the mlCloudDetect folder or adjust the path of the program to point to it in the ini file. With the Thomas Joquin software this file is created in /var/www/html/allsky/latest.jpg so edit the mlCloudDetect.py program to find the file there.  In the indi-allsky software mlCloudDetect will query the database for the correct file to analyze as long as it's on the same machine and using the default database option.

## Updating in Python
To update your installation please do the following:

    cd mlCloudDetect
    rm mlCloudDetect.ini 
    git pull
    source .venv/bin/activate
    pip3 install -r requirements.txt 

A new ini file will be created with defaults (including any new items) so you will need to re-edit the file to set your correct values.

## Running as a service under Linux
This setup allows you to manage user-specific services without requiring root privileges.

To run mlCloudDetect as a service under a Debian style Linux first edit the mlCloudDetect.service file to where the files are located then:

    mkdir -p ~/.config/systemd/user/
    cp mlCloudDetect.service ~/.config/systemd/user/

Enter the file to set the path to your mlCloudDetect install correctly.

Then use the following commands to enable and run your service.

    systemctl --user daemon-reload
    systemctl --user enable mlCloudDetect
    systemctl --user start mlCloudDetect

Ensure your service is running as follows:

    systemctl --user status mlCloudDetect

## Running mlCloudDetect under Windows 
If you don't want to run mlCloudDetect under Python directly there is a Windows version as an exe file created under PyInstaller that incorporates these requirements, so if that works for you please download the exe file from:

Version 1.0.1 
mlCloudDetect.1.0.1.exe [https://1drv.ms/u/s!AuTKPznBac46gpkthDp0epvXJUWhbA?e=XkSxLn]

also required:
* keras_model.h5           https://1drv.ms/u/s!AuTKPznBac46gpkw5jJx6PxWMKyU0A?e=EI8HKB
* labels.txt               https://1drv.ms/t/s!AuTKPznBac46gpkvcaCE3Bd_3ebYRA?e=lCADVp

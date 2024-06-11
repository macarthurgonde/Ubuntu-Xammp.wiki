1. Download XAMPP

    Go to the XAMPP official website.
    Click on the "XAMPP for Linux" button to download the installer.

Alternatively, you can download it via the terminal using wget:

sh

wget https://www.apachefriends.org/xampp-files/xampp-linux-x64-8.1.0-0-installer.run

(Replace the URL with the latest version from the XAMPP website.)
2. Make the Installer Executable

Once the download is complete, open the terminal and navigate to the directory where the installer is located. Then, make the installer executable:

sh

chmod +x xampp-linux-x64-8.1.0-0-installer.run

3. Run the Installer

Run the installer with root privileges:

sh

sudo ./xampp-linux-x64-8.1.0-0-installer.run

Follow the installation prompts.
4. Start XAMPP

To start XAMPP, use the following command:

sh

sudo /opt/lampp/lampp start

5. Stop XAMPP

To stop XAMPP, use the command:

sh

sudo /opt/lampp/lampp stop

6. Access the XAMPP Dashboard

Open your web browser and go to http://localhost to see the XAMPP dashboard.
Additional Tips

    Manage XAMPP Services: You can manage individual services like Apache, MySQL, etc., using the lampp script:

    sh

sudo /opt/lampp/lampp startapache
sudo /opt/lampp/lampp startmysql
sudo /opt/lampp/lampp startftp

Similarly, you can stop these services using stopapache, stopmysql, and stopftp.

Security: It's recommended to run the security script to secure your XAMPP installation:

sh

sudo /opt/lampp/lampp security

Uninstalling XAMPP: If you need to uninstall XAMPP, you can do so by running:

sh

sudo /opt/lampp/uninstall

Then remove the XAMPP directory:

sh

sudo rm -rf /opt/lampp

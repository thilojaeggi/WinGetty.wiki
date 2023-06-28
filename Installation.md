# WinGetty

## Overview

WinGetty is an open source REST backend for creating a private WinGet repository without having to use Azure. It allows you to host your own WinGet repository and manage packages, enabling you to create a centralized repository for your organization or personal use.

## Installation

The installation process for WinGetty is straightforward. Follow the steps below to get started:

1. Install Docker on your machine. Refer to the [official Docker documentation](https://docs.docker.com/get-docker/) for instructions specific to your operating system.
2. Clone the WinGetty repository from GitHub using the following command:
`git clone https://github.com/thilojaeggi/WinGetty.git`
3. Change into the cloned repository directory:
`cd WinGetty`
4. Open the docker-compose.yml file and modify the configuration values according to your preferences.  
The configurable options are:
* WINGETTY_SQLALCHEMY_DATABASE_URI: This parameter allows you to specify the database URI for storing WinGetty's data. By default, it is set to use SQLite with a file named database.db. You can use any database URI supported by SQLAlchemy, such as MySQL or PostgreSQL.
* WINGETTY_SECRET_KEY: This parameter sets the secret key used for securing WinGetty's sessions and other cryptographic operations. Replace the value with a random string.
* WINGETTY_ENABLE_REGISTRATION: By default, user registration is enabled (1). If you want to disable user registration, set this value to 0 after you have created your first user.
* WINGETTY_REPO_NAME: This parameter specifies the name of your WinGetty repository. You can change it to any desired name.
5. Start the WinGetty application using Docker Compose:
`docker-compose up -d`  
This command launches the WinGetty container in the background.
6. Access the web interface by opening your browser and navigating to http://localhost:8080.  
If you're running WinGetty on a remote server, replace localhost with the appropriate IP address or hostname.
7. Upon accessing the web interface for the first time, you will be prompted to register a user.

**Note: WinGet requires HTTPS for secure communication and without it nothing will work. It is recommended to put WinGetty behind a reverse proxy with a valid SSL/TLS certificate.**

By using a reverse proxy with HTTPS, you can ensure secure transmission of data between clients and WinGetty. Popular reverse proxy solutions include NGINX, Apache, and Caddy. Please refer to the documentation of your chosen reverse proxy for detailed instructions on configuring SSL/TLS certificates.

Congratulations! You have successfully installed and configured WinGetty. You can now begin managing your private WinGet repository using the web interface.

## Adding the WinGetty Repository to WinGet

Once you have WinGetty up and running, you can easily add the repository to WinGet by following these steps:

1. Access the WinGetty web interface by opening your browser and navigating to http://localhost:8080. If you're running WinGetty on a remote server, replace localhost with the appropriate IP address or hostname.
2. Log in to the web interface using your registered user credentials.
3. In the navigation menu, click on the "Setup" tab. This tab provides you with the necessary command to add the WinGetty repository to WinGet.
4. On the "Setup" page, you will see the exact command you need to enter in your command prompt or PowerShell window to register the WinGetty repository. The command will look similar to the following:
`winget source add -n WinGetty -t "Microsoft.Rest" -a https://wingetty.dev/`
This command adds the WinGetty repository as a source in WinGet.
5. Copy the command from the web interface.
6. Open your command prompt or PowerShell and paste the copied command.
7. Press Enter to execute the command. WinGet will now register the WinGetty repository as a source.

**You can now search for and install packages from your private repository using WinGet.**

Please note that the command provided in the "Setup" tab assumes that you are running WinGetty on the domain "wingetty.dev" using https. If you are running WinGetty on a remote server or using a different port, make sure to modify the command accordingly.
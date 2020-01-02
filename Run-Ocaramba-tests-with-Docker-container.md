### Install Docker
1. Download installer from - https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe

2. Follow installation wizard with admin privileges, stick with default configuration (if requested please provide admin user credentials)

3. Restart PC

4. Log in as an administrator

5. Navigate to „Edit local users and groups”, Open „Groups” folder and add your regular user  and admin user to „docker-users” group

6. Log in as a regular user, launch docker from the start menu

### Configure your local docker for windows

[[images/Docker_Settings.png]]

### Docker share your local drivers

[[images/Docker_SharedDrivers.png]]
### Build docker image  [Dockerfile](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Dockerfile)
`
docker build -t ocaramba/selenium .
`

### or Pull docker Ocaramba/Selenium image from docker [hub](https://hub.docker.com/r/ocaramba/selenium)
`
docker pull ocaramba/selenium
`

### Create container from image and start
`
docker run -it -v C:\projects\Docker:/Ocaramba ocaramba/selenium /bin/bash
`

Mount a volume from your local drive _C:\projects\Docker_ on docker container _/Ocaramba_

### Build project inside container and run tests

`
cd Ocaramba/Ocaramba.UITests/
`

`
dotnet build Ocaramba.UITests
`

`
dotnet vstest Ocaramba.UITests/bin/Debug/netcoreapp2.2/Ocaramba.UITests.dll
`


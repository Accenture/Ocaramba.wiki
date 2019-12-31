### Install Docker
1. Download installer from - https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe

2. Follow installation wizard with admin privileges, stick with default configuration (if requested please provide admin user credentials)

3. Restart PC

4. Log in as an administrator

5. Navigate to „Edit local users and groups”, Open „Groups” folder and add your regular user  and admin user to „docker-users” group

6. Log in as a regular user, launch docker from the start menu

### Configure your local docker for windows


### Build docker image  [Dockerfile](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Dockerfile)
`
docker build -t ocaramba/selenium .
`


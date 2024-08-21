Supports deployment on Linux and Mac OS environments. Windows deployment is not supported.

## 1. Install MariaDB

Install MariaDB on Linux
On Linux, different distributions have different installation methods:

### Ubuntu/Debian

```linux
sudo apt update
sudo apt install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo mysql_secure_installation
```
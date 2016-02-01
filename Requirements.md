# Requirements

What you need installed to get the webapp running.

If you have any trouble, you can also consult my [notes](https://github.com/apathinwalking/linode-config/blob/master/README.md)
 on setting up the webserver that I use for this webapp.

## Ubuntu

It'd make things a lot easier if you had Ubuntu 14.04.

Here's a [guide](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows) on installing it on a thumbdrive.

I have not yet tested getting everything setup on anything but Ubuntu 14.04.

Try at your own risk. 

## Nodejs and Npm

In order to get Nodejs 5.5.0 you have to do a non-typical install.

Still pretty easy for Ubuntu 14.04.
Just type the following into a terminal:

```
sudo apt-get install nodejs npm nodejs-legacy
sudo npm install n -g
sudo n 5.5.0
```

This should get npm to the required version as well.

## Postgres

In Ubuntu 14.04...

Do these commands:

```
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
  sudo apt-key add -
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ \
 trusty-pgdg main" >> /etc/apt/sources.list.d/postgresql.list'
sudo apt-get update
sudo apt-get install postgresql-9.5 postgresql-contrib-9.5
```

Log into newly created postgres account:

```sh
sudo -i -u postgres
```

Get the postgres prompt:

```sh
psql
```

and quit

```sql
\q
```

Creat user (use same name as your username):

```sh
creatuser <username> -d -s -P
```

Create the database for the new user:

```sh
createdb <username>
```

Connect to the db using new user

```
sudo -i -u <usrname>
psql
```

Exit psql with `\q`.

I created another db for a project I'm hosting. I made my user the owner,
 and user to connect as. Make sure encoding is UTF8.

```
createdb green-pattern-map -O <user> -U <user> -E utf8
```

Now make sure that postgres starts on reboot:

```
sudo update-rc.d postgresql enable
```

## Postgis

In Ubuntu 14.04...

Install postgis

```
sudo apt-get install postgresql-9.5-postgis-2.2
sudo apt-get install postgis
```

login to psql and enter the following:

```sql
CREATE EXTENSION postgis;
```

login to each db and do this.

### Fish Shell

I used fish shell because the scripts were quick for me to write.

I'll probably rewrite the scripts to be 100% node later.

To install in ubuntu 14.04:

```
sudo apt-add-repository ppa:fish-shell/release-2
sudo apt-get update
sudo apt-get install fish
```

### jq

In ubuntu 14.04...

Run this in a terminal. Ignore the errors after make check.

```
sudo apt-get install flex bison libtool
cd ~/Downloads
git clone https://github.com/stedolan/jq.git
cd jq
autoreconf -i
make check
sudo make install
```

### Others

Git and unzip may already be on your distribution. If not:

```
sudo apt-get install git
sudo apt-get install unzip
```

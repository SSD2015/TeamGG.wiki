## Server

### Requirements
The server application requires MariaDB. JDK8 is recommended, but 7 also can be used. The server is only tested on OS X and Linux.

### Development Installation

- Make sure that you have MariaDB and JDK installed.
- Create a database for the application

```sh
$ mysql -u root -p
MariaDB [<none>]> CREATE DATABASE exceedvote;
```

- Configure database settings at `conf/application.conf`. Change `db.default.url="jdbc:mysql://localhost/exceedvote?user=root"` to be your database name, username and password. If a password is required, add `&password=...` after the username.
- Run a development server by running `./activator run` in command line
- Required dependencies are downloaded automatically. The first time this is run it will take around 10 minutes depending on your internet connection.
- The development server will be available at `localhost:9000`. For the first time a database migration is required.

### Production installation

- Make sure that node.js is installed in addition to MariaDB
- Create a database for the application using the step outlined above
- Generate application secret by running `./activator play-generate-secret`. You'll get an application secret similar to this one: `dK[JS5v0ASPkFWrM8mL0sC;tFl>O0ND_X1gsj:l^KKL=2cf9M=e5WHMyQZlS_p@`
- Write your application secret and database settings to a new file, `conf/production.conf`

```ini
include "application"

application.secret="dK[JS5v0ASPkFWrM8mL0sC;tFl>O0ND_X1gsj:l^KKL=2cf9M=e5WHMyQZlS_p@"
db.default.url="jdbc:mysql://localhost/exceedvote?user=username&password=...."
```

- Compile the application in production mode

```sh
export SBT_OPTS="$SBT_OPTS -Dsbt.jse.engineType=Node"
./activator clean stage
```

- Run the application (note: this command should be put into autostart system like cron's `@reboot`, [initscript](http://www.freedesktop.org/software/systemd/man/systemd.service.html) or [supervisord](http://supervisord.org/))

```sh
./target/universal/stage/bin/exceedvote -Dconfig.file=/full/path/to/conf/production.conf -Dhttp.port=4646 -Dhttp.host=0.0.0.0 -DapplyEvolutions.default=true
```

(note: substitute your full path to configuration file, and change the port if necessary)

- You can config a reverse proxy (like nginx or varnish) to the application's port.

### Adding user

When the application is started the first time there is no users created. We can create new users from the administrative console but we need to create a user who can access it first.

To create a new user, run the following SQL command

```sql
INSERT INTO user (username, type) VALUES ("b5610545757", 2);
```

You then can access the new account using your Kasetsart credentials for that username.
## Installing Dependencies
We use both Docker and Bundler to provide consistent performance between machines during development, however you will only need to download Docker since Bundler and all other Rails dependencies are installed inside the Docker container automatically.

Start by downloading the latest version of Docker on your machine (Windows, Mac, or Linux).

### Windows 10 Pro, Linux, Mac
**Docker Desktop**: https://www.docker.com/products/docker-desktop

### Windows 10 Home
Please use Docker Toolbox on Windows 10 Home since it doesn't support Docker Desktop.

**Docker Toolbox**: https://docs.docker.com/toolbox/toolbox_install_windows/

<br/>

## Step 1: Downloading the Dashboard Repository

You have two options when setting up Dashboard for the first time: either use the default Dashboard configuration submodule or create your own. If you are only looking at the features of Dashboard, you can save a lot of time by using the default configuration. However, if you are a hackathon organizer and would like to make changes to Dashboard's configuration, you should follow the steps to create a custom configuration submodule. Follow either Option 1 or Option 2 below (but not both!).

### Step 1, Option 1: Use the default submodule (easier)

Note that if you follow these steps to use the default submodule, you can't modify the configuration and it will be locked onto the default values. You should use this option if you are just looking to explore Dashboard without changing the appearance or options or developing new features.

With this option, you must download the main Dashboard repository and its default configuration from Github. Navigate to the folder you would like the repository to be in in your terminal, and then running the following command:

```
git clone --recursive https://github.com/fuseumass/dashboard.git && git submodule update --init --remote
```

This will initialize the submodule for configuration, which by default is [https://github.com/fuseumass/redpandahacks-config](https://github.com/fuseumass/redpandahacks-config). It's very important that if you are developing new feature for dashboard that you use the redpandahacks configuration repository. This will ensure that when you make a pull request you aren't inadvertently changing the default configuration repository.

When you've completed this step, please proceed to Step 2.

<br/>

### Step 1, Option 2: Create your own submodule (harder)
To start, you must download the main Dashboard repository from Github. Navigate to the folder you would like the repository to be in in your terminal, and then running the following command:

`git clone https://github.com/fuseumass/dashboard.git`

Next you will create a fork of the `redpandahacks-config` repository so that you can customize Dashboard to your event. Navigate to [this example submodule repository](https://github.com/fuseumass/redpandahacks-config) and create a fork by clicking the `Fork` button on the top right-hand side of the page. You should name this fork something like `YourHackathonName-config` to distinguish it from the example repository.

![Fork Icon](images/submodule_fork_icon.png)

With this configured, you can now link the `YourHackathonName-config` submodule to your local Dashboard instance. Open the `.gitmodules` file in your local Dashboard repository that you created. The `.gitmodules` file should look something like this:
```
[submodule "hackathon-config"]
    path = hackathon-config
    url = https://github.com/fuseumass/redpandahacks-config
```
Inside this file, replace the `url = ` parameter with your new forked submodule. When you've done this, your `.gitmodules` file should look something like this:
```
[submodule "hackathon-config"]
    path = hackathon-config
    url = https://github.com/yourgithubusername/YourHackathonName-config
```


Next, you should open the `.git/config` file in your local Dashboard repository. If the file contains this...
```
[submodule "hackathon-config"]
        active = true
        url = https://github.com/fuseumass/redpandahacks-config
```
...then you should update this `url = ` field as well.


In the terminal, ensure that you are in the dashboard folder and then run the following commands:

```bash
rm -rf hackathon-config
git submodule sync
git submodule update --init --recursive --remote
```

Double check that Git has updated the configuration submodule properly by seeing whether any of the files in the `hackathon-config` folder were updated with those from the `YourHackathonName-config` repo. If it still shows up as the default RedPandaHacks, you should try the following commands to bypass the flawed behavior of the git submodule update command above:
```bash
rm -rf hackathon-config
git clone https://github.com/yourgithubusername/YourHackathonName-config hackathon-config
```

Now the `hackathon-config` folder is a submodule that tracks the Github repository you created for your fork.
Once you've verified that the `hackathon-config` folder contains the correct files, proceed to Step 2.

<br />
<br />

## Step 2: Building and Running the Docker Container
For running Dashboard locally and for cross-platform development, we have written tooling around Docker to make this simple and to avoid the challenges of using Rails on different operating systems.

**NOTE: This section is out of date, and will be updated soon with the new Docker information.**

We provide these helper shell/bash scripts:

```./docker_build.sh``` or ```./docker_build.bat``` will build the Docker container. You only need to do this once, or whenever dependencies are changed in the repository.

```./docker_run.sh``` or ```./docker_run.bat``` will start the already-built Docker container. This will start the rails webserver.

```./docker_shell.sh``` or ```./docker_shell.bat``` will open a bash shell in an already-running Docker container, or will start one with the bash shell if it's not running. This is useful for debugging or doing things like a database migrate and running rake tasks.

should install all of the dependencies on a docker image and then runs a rails server on a container based off that image with the db configurations done.

**Note:** The database is filled in with dummy data and a fake admin account is auto-created whenever a database file isn't found. This behavior can be changed in the `./docker_set_up.sh` file.

## Step 3: Running the Rails Server

**NOTE: This section is out of date, and will be updated soon with the new Docker information.**

Once you've built the docker container with `docker_build` and started it with `docker_run`, you can go to ``http://localhost:3000/`` in your browser view the login screen. 

One of a few things which might have happened if this doesn't immediately work:
 * You might need to perform a database migration. `./docker_shell.sh rails db:migrate`
 * You might need to sync the feature flags. `./docker_shell.sh rails feature_flags:feature_flags`
 * You might need to re-run the database setup script. `./docker_shell.sh ./docker_set_up.sh`
   * You can also try deleting the development database with `rm -rf db/development.sqlite3` and then run this script again.
 * You might not have configured your git submodule correctly, or the git submodule might need to be pulled.
   * First, check whether there are any files inside the `hackathon-config` folder. If it's empty, then run `git submodule update --init --recursive`
   * Second, `cd hackathon-config` and run `git pull origin master` to sync to the latest changes in the configuration repo.
 * If you've already tried these three fixes to no avail, then collect your Rails application logs in the console and web browser error message(s), Google them, and if that fails then reach out to us and we will be happy to debug!

Now you can login as an admin with these automatically generated credentials: <br/>
Email: ``admin@email.com``<br/>
Password: ``testpass``


Since the admin-facing interface is not reflective of the interface which participants and mentors see, you should next register as a participant. Go to [`http://localhost:3000`](http://localhost:3000) while logged out of the admin account (or open a new Incognito windows) and hit Register. You should be automatically logged in after you create an account, and if event applications are enabled then you can begin from there.

<br />
<br />

Congratulations! You now have a functional local version of Dashboard. From here, you can do the following things:

<br/>

Deploy your local version of dashboard to a hosting service:
- [Deployment](https://github.com/fuseumass/dashboard/wiki/Deployment)

Get familiar with the features provided in Dashboard:
- [Dashboard Feature Overview](https://github.com/fuseumass/dashboard/wiki/Feature-Overview)

Learn how to configure Dashboard and how to use the software:
- [Administration Overview](https://github.com/fuseumass/dashboard/wiki/Administration-Overview)
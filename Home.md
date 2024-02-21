#Welcome to the TuneTown wiki!

## Here's how to get started

1. Clone the repository

First, install git using the link below (Windows)

https://git-scm.com/download/win

Open your terminal or command prompt.

Navigate to the directory where you want to clone the repository using the `cd` command. 

For example, if you were to put it in a folder called GitRepositories inside of Documents:

   ```bash
   cd Documents
   cd GitRepositories
   ```

Back in your terminal or command prompt, use the `git clone` command followed by the repository's URL. For example:

   ```bash
   git clone https://github.com/sweg3302-tune-town/tune-town.git
   ```

Once you clone it, go to VSCode and open the repository folder.
___
2. Set up a Spotify Developer Account

*Do this only if you want to start pulling info from the API, the backend won't work without it*
> Go to https://developer.spotify.com/

> Login with Spotify/Set up an account

> Start a project, set the "Redirect URI" to the URL below. This will also give you a "client id" and a "client secret"

`http://127.0.0.1:5000/callback`

> in the folder that you have the repo, create a file named ".env"

> This file will be two lines long and look like this:

`CLIENT_ID = "your id"`

`CLIENT_SECRET = "your secret"`
___
3. Navigating Github

Tabs at the top:
* Code - this is where all the code is
* Issues - these are all of the "tasks" or "todo items" for the project
* Pull Requests - when you are ready to publish you contributions, this is where it will be
* Projects - all the "issues" are a part of our "Project" this is the place to view the progress of all the issues
* Wiki - where you are, come here for help/documentation
___
4. Install Dependencies

Once you successfully have the repo cloned, you have to install the necessary python packages.
In the VSCode Terminal type:

`pip3 install pipreqs`   (you might not actually need this, won't hurt)

`pip install -r requirements.txt`

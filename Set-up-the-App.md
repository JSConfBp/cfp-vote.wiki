Fork this repo, then go to Heroku and create a new App there. Connect it to GitHub, you can turn on automatic deployments

![Connect your Heroku app to GitHub](https://raw.githubusercontent.com/JSConfBp/cfp-vote/master/docs/heroku-github-connect.png)

If your App is connected to GitHub, go to it's Settings tab, and edit the config vars:

* **ADMINS**  
list of GitHub usernames who can act as admin (adding removing users and settings)  
example: `["necccc"]`
* **GITHUB_CLIENT_ID**
* **GITHUB_CLIENT_SECRET**  
these are displayed on your GitHub Org OAuth application page
* **GITHUB_REDIRECT_URI**  
this should point to a path on this app, like this  
https://__HEROKU_APP_NAME__.herokuapp.com/oauth

If you've added these, go to the Deploy tab on Heroku, scroll to the bottom, and do a manual deploy .

![Manual deploy to Heroku](https://raw.githubusercontent.com/JSConfBp/cfp-vote/master/docs/heroku-manual-deploy.png)

### Do not forget to update your GitHub OAuth app URLs!

Go back to the OAuth settings on GitHub, and edit the URLs.

* your "Application URL" is the Heroku app url, something like this  
https://__HEROKU_APP_NAME__.herokuapp.com/

* the "Authorization callback URL" is the `/oauth` path on the app  
https://__HEROKU_APP_NAME__.herokuapp.com/oauth


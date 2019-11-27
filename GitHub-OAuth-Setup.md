To set up Oauth with github, visit your the Oauth applications page of your GitHub Org, for example https://github.com/organizations/__YOUR_ORG__/settings/applications

![The OAuth menu in your Org Settings](https://raw.githubusercontent.com/JSConfBp/cfp-vote/master/docs/oauth-menu.png)

Create a new application. For now, enter some random URL in the "Authorization callback URL" and the "Application URL" part. You have to update these a bit later, when the setup is ready.

![New OAuth Application form](https://raw.githubusercontent.com/JSConfBp/cfp-vote/master/docs/oauth-new-app.png)

When you've saved the new Application, it will show you your OAuth Secrets, similar to this.

![OAuth Secrets](https://raw.githubusercontent.com/JSConfBp/cfp-vote/master/docs/oauth-secrets.png)

These will be needed by the CFP vote app to authenticate your team members.
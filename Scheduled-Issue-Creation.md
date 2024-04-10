# GH Token

For the GitHub action to be able to run, it needs an access token. Inside the workflow it's referenced as `GH_TOKEN: ${{ secrets.GH_TOKEN }}`.

If you need to create a new one, these are the steps:

1. Create a Personal Access Token
   - Go to your GitHub profile settings.
   - Navigate to **Developer settings > Personal access tokens > Generate new token**.
   - Give your token a descriptive name, select an expiration period, and then select the scopes or permissions you want to grant this token. For accessing a private repository, you'll need to select at least the `repo` scope, which grants full control of private repositories.
   - Click **Generate token** at the bottom of the page.
   - **Important:** Make sure to copy your new personal access token now. You won’t be able to see it again!
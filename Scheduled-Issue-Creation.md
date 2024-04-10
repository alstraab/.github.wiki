## URL
https://docs.github.com/en/actions/managing-issues-and-pull-requests/scheduling-issue-creation

## GH Token

For the GitHub action to be able to run, it needs an access token. Inside the workflow it's referenced as `GH_TOKEN: ${{ secrets.GH_TOKEN }}`.

If you need to create a new one, these are the steps:

1. Create a Personal Access Token
   - Go to your GitHub profile settings.
   - Navigate to **Developer settings > Personal access tokens > Generate new token**.
   - Give your token a descriptive name (e.g. "GitHub Action Issue Creation", select no expiration date, and then select the `repo` scope only.
   - Click **Generate token** at the bottom of the page.
   - **Important:** Make sure to copy your new personal access token now. You won’t be able to see it again!

2. Add the PAT to Your Repository Secrets:
    - Navigate to the `.github` repository.
    - Go to **Settings > Secrets and variables > Actions**.
    - If there's a `GH_TOKEN` present, click on the Edit button to update its value. Otherwise, you have to click on **New repository secret** and create the `GH_TOKEN`.
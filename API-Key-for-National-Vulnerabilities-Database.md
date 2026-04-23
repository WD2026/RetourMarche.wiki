## Getting an API Key for the NVD Database

1. Go to <https://nvd.nist.gov/developers/request-an-api-key>
2. Fill in the simple form and check the "Agree to Terms" box
3. Instructions for getting the key and a UUID are sent to your email.  I used my ku.th address.
4. Follow the instructions. Carefully record the key in a file not saved in Git.

Store the key as a Secret in the Github Repo

1. Open the repository on GitHub in a web browser.
2. Go to Settings.
3. Go to Secrets and variables.
4. Go to Actions.
5. Click New "Repository Secret".
6. Set the name to NVD_API_KEY.
7. Paste the value of your NVD API key.
8. Save.
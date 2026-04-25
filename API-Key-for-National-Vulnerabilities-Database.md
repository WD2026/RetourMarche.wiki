## NVD API Key and OWASP Vulnerability Scanner

The OWASP Vulnerability Checker uses data from the National Vulnerability Database (NVD)
maintained by NIST of the U.S.  If you do not have an API Key, access is severely rate-limited
and the OWASP Vulnerability Checker may (and does) fail.

You need to get an API key and store it as a Repository "secret" with the expected key name.

This is described in OWASP Dependency Check Github project:

<https://github.com/dependency-check/DependencyCheck>


## Getting an API Key for the NVD Database

1. Go to <https://nvd.nist.gov/developers/request-an-api-key>
2. Fill in the simple form and check the "Agree to Terms" box
3. Instructions for getting the key and a UUID are sent to your email.  I used my ku.th address.
4. Follow the instructions. Carefully record the key in a file not saved in Git.

Store the key as a Secret in the Github Repository:

1. Open the repository on GitHub in a web browser.
2. Go to Settings.
3. Go to Secrets and variables.
4. Go to Actions.
5. Click New "Repository Secret".
6. Set the name to NVD_API_KEY.
7. Paste the value of your NVD API key.
8. Save.
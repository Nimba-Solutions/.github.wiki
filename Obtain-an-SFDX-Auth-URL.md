---

## How to Obtain an `sfdxAuthUrl`

To securely authenticate into Salesforce using OAuth tokens, you can generate an `sfdxAuthUrl`. This is especially useful for CI/CD pipelines and other automated environments.

### Steps to Obtain `sfdxAuthUrl`

1. **Log in to Salesforce:**
   - Open your terminal or command prompt.
   - Use the Salesforce CLI to log in to your Salesforce org by running the following command:
     ```bash
     sfdx auth:web:login -d -a MyAlias
     ```
   - This command will open a browser window where you can log in to Salesforce. After logging in, your org will be authenticated with the Salesforce CLI.

2. **Generate the Auth URL:**
   - After logging in, generate the `sfdxAuthUrl` by running:
     ```bash
     sfdx force:org:display -u MyAlias --verbose
     ```
   - Replace `MyAlias` with the alias you used when logging in.
   - The command will display the details of the authenticated org, including the `sfdxAuthUrl`.

3. **Copy the Auth URL:**
   - Look for the line that starts with `SFDX Auth Url` and copy the URL provided. It will look something like this:
     ```
     force://<client_id>:<client_secret>@<instance_url>/<refresh_token>
     ```

4. **Use the Auth URL:**
   - You can use this `sfdxAuthUrl` in CI/CD pipelines or other environments where you need to authenticate programmatically.

### Important Notes:
- **Security**: Handle the `sfdxAuthUrl` securely, as it contains sensitive information that can provide access to your Salesforce org.
- **Token Expiration**: Be aware that the refresh token included in the URL might have an expiration policy, depending on your Salesforce org settings.

---

You can copy and paste this directly into your GitHub repository's Secrets.
# Experiment 7 – Jenkins CI Pipeline

Automate a JavaScript calculator check when code is pushed to GitHub.

## Files

- `app.js` – calculator calculation and test
- `Jenkinsfile` – Jenkins pipeline

## Pipeline stages

| Stage | Action |
|---|---|
| Checkout | Fetch code using `checkout scm` |
| Build | Check syntax with `node --check app.js` |
| Test | Execute the test using `node app.js` |
| Run Application | Run the script after the test passes |

## Procedure (Windows)

### 1. Install prerequisites

Install Jenkins with compatible Java, Git and Node.js. Verify with `java -version`, `git --version` and `node -v` in CMD. Ensure Git and Node.js are on the Jenkins agent's PATH. Restart the Jenkins service after PATH changes.

### 2. Prepare GitHub

Create a repository containing `app.js` and `Jenkinsfile` at the root. A passing app example is

```javascript
let sum = 10 + 20;
if (sum !== 30) throw Error("Test failed");
console.log("Test passed");
```

### 3. Configure Jenkins

1. Open http://localhost:8080 if using the default port.
2. Ensure the Pipeline, Git and GitHub plugins are installed.
3. Select **New Item**, name it `Experiment-7`, and choose **Pipeline**.
4. In the Pipeline section select **Pipeline script from SCM → Git**.
5. Enter your GitHub repository URL, branch `*/main`, and Script Path `Jenkinsfile`.
6. Save and click **Build Now**. Open **Console Output** and check for `Finished: SUCCESS`.

### 4. Configure the webhook

1. In the job's **Configure → Build Triggers**, enable **GitHub hook trigger for GITScm polling**. Save.
2. GitHub needs a publicly reachable HTTPS webhook endpoint. For temporary local testing, install Cloudflare's `cloudflared` with `winget install --id Cloudflare.cloudflared`.
3. Run `cloudflared tunnel --url http://localhost:8080` in CMD. Copy the generated HTTPS URL and keep CMD open.
4. In GitHub **Settings → Webhooks → Add webhook**, set Payload URL to the generated URL followed by `/github-webhook/`. Choose `application/json` and **Just the push event**. Save.
5. Commit a comment change to `app.js`. Check **Recent deliveries** in GitHub and **Build History** in Jenkins.
6. Stop the tunnel with Ctrl+C after testing. A new tunnel can generate a different URL, so update the webhook when needed.

**Security:** A direct tunnel to port 8080 publicly exposes Jenkins. Use a restricted proxy that allows only the webhook endpoint and validates GitHub signatures for a safer setup. Avoid production use of Quick Tunnels.

### 5. Test failure

Change the expected sum from 30 to 40 and commit. The Test stage should fail and Run Application should be skipped. Restore 30 and commit to verify recovery.

## Error cases

| Error | Fix |
|---|---|
| Localhost unavailable | Check the Jenkins service and configured port. |
| Failed to connect to host | Check that cloudflared is running and the webhook uses its current URL. |
| Cloudflare 502 | Check Jenkins locally and verify the tunnel port and protocol. |
| Webhook 404 | Check the /github-webhook/ path and GitHub plugin. |
| Delivery succeeds but no build | Check the job trigger, repository URL, branch and new revision. |
| Node is not recognized | Install Node.js on the agent, update PATH and restart Jenkins. |
| Test failed | Check the expected sum in app.js. |
| Jenkinsfile not found | Check Script Path and branch. |

## Screenshots

Capture the successful stages, console output, webhook delivery and failed test. Hide credentials and live tunnel URLs.

## References

- [Jenkins GitHub plugin](https://plugins.jenkins.io/github/)
- [GitHub webhook deliveries](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/viewing-webhook-deliveries)
- [Cloudflare Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)

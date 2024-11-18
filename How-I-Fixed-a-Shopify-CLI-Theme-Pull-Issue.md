# Issue: Error When Pulling Theme Using Theme ID in Shopify CLI
### Command Run:
```
shopify theme pull -s theme-name -t 16510175355
```
### Error Faced:
When attempting to pull the theme, I encountered the following error stack trace:

To investigate the issue, examine this stack trace:
```
    at spawn (node:internal/child_process:420)
    at spawn (node:child_process:759)
    at baseOpen (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/open-MZGVNFZO.js:120)
    at async openURL (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/chunk-PJKCWDDX.js:25239)
    at async requestDeviceAuthorization (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/chunk-5OP2SA7G.js:3154)
    at async executeCompleteFlow (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/chunk-5OP2SA7G.js:3454)
    at async ensureAuthenticated (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/chunk-5OP2SA7G.js:3428)
    at async ensureAuthenticatedAdmin (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/chunk-MMQOVZDR.js:66)
    at async pull (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/index.js:152528)
    at run (Users/Hannan/AppData/Roaming/npm/node_modules/@shopify/cli/dist/index.js:152596)
```
### Possible Causes:
Antivirus: The antivirus software on your system may be interfering (in my case, this was the main issue).  
Old Node.js Version: An outdated Node.js version can cause compatibility issues.  
Shopify CLI Version: Running an outdated version of Shopify CLI can lead to errors.  
### Steps to Resolve:
Update Node.js: Ensure you are using the latest stable version of Node.js.  
Update Shopify CLI: Run the command to update your Shopify CLI to the latest version.  
Disable Antivirus: Temporarily disable your antivirus software to test if it’s causing the issue.  
This entry provides clear guidance for others who might face the same problem, along with the steps you took to resolve it.  
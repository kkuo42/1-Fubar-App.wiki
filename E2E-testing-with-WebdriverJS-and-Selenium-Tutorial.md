# E2E Testing Tutorial
## FAQ
What is WebDriver?
- WebDriver is an API through which you can automate broswer actions.

What is Selenium?
- Selenium is a server that be hosted through which WebDriver can manipulate a hosted broswer.

Do I need to install WebDriver?
- Yes, but it's included in the package.json so you just need to use the command "npm i".

Do I need to install Selenium?
- No, we don't need to install Selenium because we are using SauceLabs as our cloud testing service (they host Selenium for us).

What do I need to do to get E2E testing working?
- You just need to modify your PATH variable so our test script can call the ChromeWebDriver included in the repo. This is detailed below.

## How to modify PATH variable to setup local E2E testing:

1. Pull and npm install the latest change.
2. Use "pwd" to find the current path of the git directory, THAT DIRECTORY.
3. Replace THAT DIRECTORY with the directory found earlier in the following command
   
   `echo export PATH="{THAT DIRECTORY}/bin:$PATH" >> ~/.bash_profile`
4. Restart your terminal
5. Use "npm test"



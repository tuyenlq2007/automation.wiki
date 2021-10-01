 Applitool, Cypress Web, Python Appium Mobile
`########CYPRESS##################
I have the same problem with steps above.
Fortunately, I run cypress.
'
I've created script inside package.json:
{
  "scripts": {
    "test": "cypress open"
  }
}
'
New project: mkdir foo
npm init -y
npm install --save-dev cypress
cd ./node_modules\.bin\
npm run test

#######APPLITOOL################

cd foo
npm i -D @applitools/eyes-cypress
npx eyes-setup
set APPLITOOLS_API_KEY="6LYKklZffuj67hg72AYBvzkkrI8MRVec8j02fihM0tU110"

Create test

npx cypress open

#######example codelab.js#################
'
describe("AppTest", () => {

    it(`ultraFastTest`, function () {
        // Navigate to the url we want to test
        // ⭐️ Note to see visual bugs, run the test using the above URL for the 1st run.
        // but then change the above URL to https://demo.applitools.com/index_v2.html
        // (for the 2nd run)
        cy.visit('https://demo.applitools.com');

        // Call Open on eyes to initialize a test session
        cy.eyesOpen({
            appName: 'Demo App - Cypress',
            testName: 'Smoke Test - Cypress',
        })

        // check the login page with fluent api, see more info here
        // https://applitools.com/docs/topics/sdk/the-eyes-sdk-check-fluent-api.html
        cy.eyesCheckWindow({
            tag: "Login Window",
            target: 'window',
            fully: true
        });

        cy.get('#log-in').click()

        // Check the app page
        cy.eyesCheckWindow({
            tag: "App Window",
            target: 'window',
            fully: true
        });
		
		// Check the app page
        cy.eyesCheckWindow({
            tag: "new App Window",
            target: 'window',
            fully: true
        });
        // Call Close on eyes to let the server know it should display the results
        cy.eyesClose()
    });

});
'

#######PYTHON##################
cd C:\Users\tuyen.lequang\AppData\Local\Programs\Python\Python39


#######APPIUM##################
Install appium
Install android sdk
Open android studio
Tools > AVD Manager
cd C:\Users\tuyen.lequang\AppData\Local\Android\Sdk\platform-tools
adb devices
get device name
###########exsample ApplitoolAppium.py############
'
from appium import webdriver
from applitools.selenium import Eyes



class AppiumTest():
    # Initialize the eyes SDK and set your private API key.
    eyes = Eyes()
    eyes.api_key = '6LYKklZffuj67hg72AYBvzkkrI8MRVec8j02fihM0tU110'

    # Set the desired capabilities.
    desired_caps = {}
    desired_caps['platformName'] = 'Android'
    desired_caps['appPackage'] = 'com.experitest.ExperiBank'
    desired_caps['deviceName'] = 'emulator-5554'
    desired_caps['appActivity'] = '.LoginActivity'
    desired_caps['app'] = 'c:\\eribank.apk'
    
    wd = webdriver.Remote('http://127.0.0.1:4723/wd/hub', desired_caps)
    wd.implicitly_wait(60)

    try:

        # Start the test.
        eyes.open(driver=wd, app_name='EriBank', test_name='EriBank!')
        
        if len(wd.find_elements_by_xpath("//*[@text='OK']")) > 0:
            wd.find_element_by_xpath("//*[@text='OK']").click();
        # Find location of Elements and perform action.
        wd.find_element_by_xpath("//*[@text='Username']").send_keys('company')
        wd.find_element_by_xpath("//*[@text='Password']").send_keys('company')
        wd.find_element_by_xpath("//*[@text='Login']").click()
        
        # Visual UI testing
        eyes.check_window('EriBank Login')

    finally:

        # Close the app.
        wd.quit()

        # Close the test
        eyes.close()

`
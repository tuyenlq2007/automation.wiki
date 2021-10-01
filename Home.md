 Applitool, Cypress Web, Python Appium Mobile
`########CYPRESS##################
I have the same problem with steps above.
Fortunately, I run cypress.
I've created script inside package.json:
{
  "scripts": {
    "test": "cypress open"
  }
}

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
###########exsample AppiumTest.py############
import unittest
from appium import webdriver


class AppiumTest(unittest.TestCase):
    dc = {}
    driver = None

    def setUp(self):
        # This is the Application and ‘app’ desired capability to specify a path to Appium.
        self.dc['app'] = "c:\\eribank.apk"
        # appPackage and appActivity  desired capability specify app details to Appium
        self.dc['appPackage'] = "com.experitest.ExperiBank"
        self.dc['appActivity'] = ".LoginActivity"
        # platformName desired capability specify platform detail to Appium
        self.dc['platformName'] = 'Android'
        # deviceName desired capability specify the device id detail to Appium
        # device id is got from running adb devices command in PC
        self.dc['deviceName'] = 'emulator-5554'
        # Creating the Driver by passing Desired Capabilities.
        self.driver = webdriver.Remote("http://localhost:4723/wd/hub", self.dc)

    def testFirstAutomation(self):
        if len(self.driver.find_elements_by_xpath("//*[@text='OK']")) > 0:
            self.driver.find_element_by_xpath("//*[@text='OK']").click();
        # Find location of Elements and perform action.
        self.driver.find_element_by_xpath("//*[@text='Username']").send_keys('company')
        self.driver.find_element_by_xpath("//*[@text='Password']").send_keys('company')
        self.driver.find_element_by_xpath("//*[@text='Login']").click()

    def tearDown(self):
        self.driver.quit()


if __name__ == '__main__':
    unittest.main()`
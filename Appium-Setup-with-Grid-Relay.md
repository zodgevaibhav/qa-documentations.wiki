# **Setup Appium with Selenium Grid (Relay Feature)**

## **Preparation**
     ### Install Android SDK and Build Tool
            sudo apt-get -y install android-sdk-build-tools
            sudo apt install adb
     ### Install Appium
            sudo apt install npm
            sudo apt-get install build-essential curl git m4 ruby texinfo libbz2-dev libcurl4-openssl-dev libexpat-dev libncurses-dev zlib1g-dev
            sudo npm install -g appium
            sudo npm install wd  



## Steps 1 : Start Selenium grid
       java -jar selenium-server-4.2.1.jar hub

## Step 2 : Start appium server
       appium

## Step 3 : Start Selenium Grid Relay
    
      java -jar selenium-server-4.2.1.jar node --detect-drivers false --max-sessions 4 -p 5551 --log-level "fine" --service-url http://localhost:4723/wd/hub --service-configuration max-sessions=2 stereotype='{"platformName": "android","browserName": "Android","appium:platformVersion": "14.5"}}'
          

## Reference

### Grid Relay Options - https://www.selenium.dev/documentation/grid/configuration/cli_options/
### Automation Framework to TryOut - https://github.com/innovativeQALab/iqa-automation-framework





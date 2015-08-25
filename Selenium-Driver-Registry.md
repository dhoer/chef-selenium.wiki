In Selenium cookbook v3.x, drivers can now self register with Selenium.  This allows developers to easily build their 3rd party driver cookbooks outside of Selenium cookbook.

How the self register works:

1. The driver cookbook includes selenium default recipe to ensure the selenium home directory along with the driver subdirectory is created (e.g. `C:/selenium/drivers`).
2. The driver cookbook installs the driver in a location outside of the selenium path or as a directory under the driver subdirectory (e.g. `C:/selenium/drivers/chromedriver/...`).
3. The driver cookbook writes a `.driver` file to drivers subdirectory (e.g. `C:/selenium/drivers/chrome.driver`) that contains the following:
  * name - name of driver e.g. `ChromeDriver`
  * version - version of driver e.g. `1.0.0`
  * arg - the argument - including -D option - to append to selenium-server-standalone.jar startup string (e.g. `-Dwebdriver.chrome.driver="C:/selenium/drivers/chromedriver/chromedriver.exe"`)
4. During the selenium node installation, it will read in all of the `.driver` files appending the argument string to the selenium-server-standalone.jar startup string (e.g. `"C:\\Program Files (x86)\\Java\\jdk1.8.0_60\\bin\\java.exe" -jar "C:/selenium/server/selenium-server-standalone.jar" -role node -nodeConfig "C:/selenium/config/selenium_node.json" -Dwebdriver.chrome.driver="C:/selenium/drivers/chromedriver/chromedriver.exe" -log "C:/selenium/log/selenium_node.log"`).

**Example chrome.driver file**
```
name=ChromeDriver
version=1.0.0
arg=-Dwebdriver.chrome.driver="C:/selenium/drivers/chromedriver/chromedriver.exe"
```

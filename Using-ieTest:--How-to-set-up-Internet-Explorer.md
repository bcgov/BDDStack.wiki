In order to use **ieTest**, you need change the set up of Internet Explorer:

1. Change IE Settings 
2. Change Registry 

### Change IE Settings

On IE 7 or higher on Windows Vista or Windows 7, you must set the Protected Mode settings for each zone to be the same value. The value can be on or off, as long as it is the same for every zone. To set the Protected Mode settings, choose "Internet Options..." from the Tools menu, and click on the Security tab. For each zone, there will be a check box at the bottom of the tab labeled "Enable Protected Mode".  

Additionally, "Enhanced Protected Mode" must be disabled for IE 10 and higher. This option is found in the Advanced tab of the Internet Options dialog.

The browser zoom level must be set to 100% so that the native mouse events can be set to the correct coordinates.

It is also suggested to add your web site under to test to trusted domains.

## Change Registry

**For IE 11 only**, you will need to set a registry entry on the target computer so that the driver can maintain a connection to the instance of Internet Explorer it creates. 

For 32-bit Windows installations, the key you must examine in the registry editor is **HKEY\_LOCAL\_MACHINE\\SOFTWARE\\Microsoft\\Internet Explorer\\Main\\FeatureControl\\FEATURE\_BFCACHE**. 

For 64-bit Windows installations, the key is 
**HKEY\_LOCAL\_MACHINE\\SOFTWARE\\Wow6432Node\\Microsoft\\Internet Explorer\\Main\\FeatureControl\\FEATURE\_BFCACHE**. 

Please note that the FEATURE\_BFCACHE subkey may or may not be present, and should be created if it is not present. Important: Inside this key, **create a DWORD value named iexplore.exe with the value of 0.**

![](https://github.com/rstens/BDDStack/blob/master/images/regie.png)

## Used Links:

https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver
https://github.com/SeleniumHQ/selenium/wiki/DesiredCapabilities
https://github.com/seleniumhq/selenium-google-code-issue-archive/issues/6511
https://github.com/seleniumhq/selenium-google-code-issue-archive/issues/5116
https://seleniumhq.github.io/selenium/docs/api/java/org/openqa/selenium/ie/InternetExplorerDriver.html

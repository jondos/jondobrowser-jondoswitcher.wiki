jondoswitcher can display notification for survey.  
### Current behavior  
 * if the user clicks on the "click here" button, then notification box disappears and will never be shown again even after update.  
 * If the user doesn't click the button, this notification will be there on every browser start/restart.  

### Changing notification strings  
The labels, texts and urls can be configured for each locales.  
These locale files are located in content/locale/[en-US or de]/jondoswitcher.properties.  
At the end of jondoswitcher.properties there are survey.message, survey.buttonText and survey.url.  
E.g. 
```
survey.message=Scientific study: We ask you to participate in an anonymous, scientific study, in order to support the development of this browser.
survey.buttonText=Click here
survey.url=https://m-chair.survey.uni-frankfurt.de/index.php/111818?lang=en
```

### How to re-enable survey notification  
Open `about:config` in JonDoBrowser.  
Search for `extensions.jondoswitcher.show_survey_info`.  
Double-click the `value` field to toggle it back to `true`.  
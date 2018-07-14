## `nemo.driver`

This is an instance of [`selenium-webdriver.WebDriver`](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebDriver.html).

Thus, you can consult the `selenium-webdriver` API docs for complete details.

## `nemo.view`

This is the set of convenience methods provided by the [`nemo-view`](https://www.npmjs.com/package/nemo-view) module.

### Generic methods:

|Method|Arguments|Returns|Description|
|---|---|---|---|
|_find||||
|_finds||||
|_present||||
|_visible||||
|_wait||||
|_waitVisible||||
|_optionValue||||
|_optionText||||
|_firstVisible||||

### Locator methods

|Method|Arguments|Returns|Description|
|---|---|---|---|
|`{locator}`||||
|`{locator}By`<br/>`{locator}.by`||||
|`{locator}Present`<br/>`{locator}.present`||||
|`{locator}Wait`<br/>`{locator}.wait`||||
|`{locator}WaitVisible`<br/>`{locator}.waitVisible`||||
|`{locator}Visible`<br/>`{locator}.visible`||||
|`{locator}OptionText`<br/>`{locator}.optionText`||||
|`{locator}OptionValue`<br/>`{locator}.optionValue`||||
|`{locator}TextEquals`<br/>`{locator}.textEquals`||||
|`{locator}AttrEquals`<br/>`{locator}.attrEquals`||||


Any method returning a `WebElement` is returning an instance of [`selenium-webdriver.WebElement`](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebElement.html)
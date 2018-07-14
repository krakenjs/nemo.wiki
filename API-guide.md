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
|{locator}||||
|{locator}By or <br/>{locator}.by||||
|{locator}Present or <br/>{locator}.present||||
|{locator}Wait or <br/>{locator}.wait||||
|{locator}WaitVisible or <br/>{locator}.waitVisible||||
|{locator}Visible or <br/>{locator}.visible||||
|{locator}OptionText or <br/>{locator}.optionText||||
|{locator}OptionValue or <br/>{locator}.optionValue||||
|{locator}TextEquals or <br/>{locator}.textEquals||||
|{locator}AttrEquals or <br/>{locator}.attrEquals||||



Any method returning a `WebElement` is returning an instance of [`selenium-webdriver.WebElement`](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebElement.html)
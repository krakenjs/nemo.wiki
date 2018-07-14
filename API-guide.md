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
|_locator_||||
|_locator_By or _locator_.by||||
|_locator_Present or _locator_.present||||
|_locator_Wait or _locator_.wait||||
|_locator_WaitVisible or _locator_.waitVisible||||
|_locator_Visible or _locator_.visible||||
|_locator_OptionText or _locator_.optionText||||
|_locator_OptionValue or _locator_.optionValue||||
|_locator_TextEquals or _locator_.textEquals||||
|_locator_AttrEquals or _locator_.attrEquals||||


Any method returning a `WebElement` is returning an instance of [`selenium-webdriver.WebElement`](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebElement.html)
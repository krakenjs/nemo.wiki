## `nemo.driver`

This is an instance of [`selenium-webdriver.WebDriver`](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebDriver.html).

Thus, you can consult the `selenium-webdriver` API docs for complete details.

## `nemo.view`

This is the set of convenience methods provided by the [`nemo-view`](https://www.npmjs.com/package/nemo-view) plugin, included with nemo.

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

These methods are generated for each locator in each locators JSON file, when a locator directory is specified to `nemo-view`. E.g.

```js
"plugins": {
    "view": {
      "module": "nemo-view",
      "arguments": ["path:locator"]
    }
  },
```

And with associated directory and files:


```
<nemo base directory>
   |- locator
      |- bank.json
      |- card.json
      |- login.json
      |- nav.json
```

You will get back a set of locator methods under the following namespaces:

```
nemo.view.bank
nemo.view.card
nemo.view.login
nemo.view.nav
```

They can be used as follows:

```js

describe('PayFriend payment methods', function () {
  beforeEach(async function () {
    let nemo = this.nemo;
    let {nav, login, card} = nemo.view;
    await nemo.driver.get(nemo.data.baseUrl);
    await nav.jsLoaded.wait();
    await login.email().sendKeys('me@mine.com');
    await login.password().sendKeys('p4w3rD!');
    await login.button().click();
    await card.form.waitVisible(3000);
  });
  afterEach(async function () {
    let nemo = this.nemo;
    let {nav, login} = nemo.view;
    await nav.logoutLink().click();
    await login.form.waitVisible(3000);
  });

  it('try adding a credit card', async function () {
    let nemo = this.nemo;
    let {card} = nemo.view;
    await card.form.waitVisible(5000);
    await card.ccn().sendKeys(nemo.data.ccn);

    // do we have the CC type dropdown?
    if (await card.cctype.present()) {
      await card.cctype.optionValue('Misa');
    }
    await card.button().click();
    await nemo.view._waitVisible(nemo.data.result, 5000);
  });

  it('should try adding a bank account', async function () {
    let nemo = this.nemo;
    let {nav, bank} = nemo.view;
    await nav.bankLink().click();
    await bank.form.waitVisible(3000);
    await bank.ban().sendKeys(nemo.data.bn);
    await bank.brn().sendKeys('343434');
    await bank.button().click();
    await nemo.view._waitVisible(nemo.data.result);
  });
});
```
Each including a set of helper methods for each locator as documented below. And usable as follows:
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
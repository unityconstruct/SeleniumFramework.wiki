#Base Class logic
* [Selenium Framework Walkthrough Pages](https://unityconstruct.org/uc/node/331)

`public class BaseClassPage{`
   ``
   `public static WebDriver driver; //makes driver static when constructor called`
   ``
   `//non-static driver is passed & static driver is returned`
   `public BaseClassPage(WebDriver driver){ `
      `BaseClassPage.driver = driver; //statically references driver now`
   `}`
`}`

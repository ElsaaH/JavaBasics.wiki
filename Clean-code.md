Reading Book -- Clean Code

## Variable Naming
* Don't name a variable contains `Info` `Data`, e.g. `ProductInfo`, `ProductData`. No difference between the two, another example is like:
getAccountInfo(), getAccount().

* If a variable is used very frequently, we should give it a variable name that easy to search. When scope is small, like in a for loop, we could use single letter variable, like `i` `j` `k`.

* do not use variable name suffix like `m_desc`, more code you read, more attention on meaningful words.

* Interface & Implementation for abstract factory name convention: `ShapeFactory & ShapeFactoryImpl`

* Class and Object name should be noun, e.g. Customer, WikiPage, Account. **Avoid** Manager, Processor verbs.

* method name should be verbs or verb phrase

* Keep your variable consistent, do not use similar words to cause confusion, like `manager` `controller` `driver`, it is hard to tell the difference between `DeviceManager` & `Protocal-Controller`

* avoid ambiguity

* Don't be afraid to use CS terms, only developer will read your code

## Method 
* Try to make method small/short

* if else while's body should only contain one line of code, that is a method, so the author thought a method should only have 1 ～ 2 level indentation.

* Only do one thing in a method, please read the original $3.1 in the book

* Abide by SLAP: Single Level of Abstraction Principle, [ref link](https://dzone.com/articles/slap-your-methods-and-dont-make-me-think) to explain this idea

### How to write good `switch` statement





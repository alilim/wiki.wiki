
# BEM 
**[BEM](http://getbem.com/)** (*Block*, *Element*, *Modifier*) is a component-based approach to web development. The idea behind it is to divide the user interface into independent blocks. This makes interface development easy and fast even with a **complex UI**, and it allows reuse of existing code without copying and pasting.  
  
**Example**  
```css
/* Block component */
.nav {}
/* Element that depends upon the block */
.nav__header {}
/* Modifier that changes the style of the block */
.nav--small {}
```
    
   
## BLOCK  
A functionally independent page component that can be reused. In HTML, blocks are represented by the class attribute.  
   
```html
<div class="header"></div>
```
  
Blocks can be nested in each other.
  
```html
<div class="header">
  <div class="logo"></div>
</div>
```
   
*Note*   
* The block name describes its purpose ("What is it?" — menu or button), not its state ("What does it look like?" — red or big).
* The block shouldn't influence its environment, meaning you shouldn't set the external geometry (margin) or positioning for the block.
* You also shouldn't use CSS tag or ID selectors when using BEM.
* Blocks can be nested in each other.
* You can have any number of nesting levels.

   
## ELEMENT  
A composite part of a block that can't be used separately from it.  
   
```html
<div class="header">
  <div class="logo">
    <img class="logo__img" />
    <p class="logo__text"></p>
  </div>
</div>
```
  
Element can be nested. An element is always part of a block, not another element. This means that element names can't define a hierarchy such as block__elem1__elem2.
   
**Wrong Nested Block**  
```html
<div class="header">
  <div class="header__logo">
    <img class="header__logo__img" />
    <p class="header__logo__text"></p>
  </div>
</div>
```
**Right Nested Block**  
```html
<div class="header">
  <div class="logo">
    <img class="logo__img" />
    <p class="logo__text"></p>
  </div>
</div>

- OR -

<div class="header">
  <div class="header__logo">
    <img class="header__img" />
    <p class="header__text"></p>
  </div>
</div>
<form class="search-form">
  <div class="search-form__content">
    <input class="search-form__input">
    <button class="search-form__button">Search</button>
  </div>
</form>
```
*Note*   
* The element name describes its purpose ("What is this?" — item, text, etc.), not its state ("What type, or what does it look like?" — red, big, etc.).
* The structure of an element's full name is block-name__element-name. The element name is separated from the block name with a double underscore (__).
* Elements can be nested inside each other.
* You can have any number of nesting levels.
* An element is always part of a block, not another element. This means that element names can't define a hierarchy such as block__elem1__elem2.

  
## MODIFIER  
An entity that defines the appearance, state, or behavior of a block or element. 
   
```html
<div class="header">
  <div class="header__logo">
    <img class="header__img--big" />
    <p class="header__text_red"></p>
  </div>
  <div class="header__title_theme_bold"></div>
</div>

- OR - 

<div class="header">
  <div class="header__logo">
    <img class="header__img--big" />
    <p class="header__text--red"></p>
  </div>
  <div class="header__title--theme--bold"></div>
</div>
```
*Note*   
* The modifier name describes its appearance ("What size?" or "Which theme?" and so on _ / -- size_s or theme_islands), its state ("How is it different from the others?" — disabled, focused, etc.) and its behavior ("How does it behave?" or "How does it respond to the user?" — such as directions_left-top / directions--left--top).
* The modifier name is separated from the block or element name by a single underscore (_), double minus (--).
* the structure of the modifier's full name follows the pattern:
```
block-name_modifier-name / block-name--modifier-name
block-name__element-name_modifier-name / block-name__element--name_modifier-name
```
* Used when the modifier value is important. For example, "a menu with the islands design theme": menu_theme_islands / menu--theme--islands.
* The structure of the modifier's full name follows the pattern:
```
block-name_modifier-name_modifier-value / block--name_modifier--name_modifier-value
block-name__element-name_modifier-name_modifier-value / block-name__element--name_modifier--name_modifier-value
```
* A modifier can't be used alone, From the BEM perspective, a modifier can't be used in isolation from the modified block or element. A modifier should change the appearance, behavior, or state of the entity, not replace it.

## MIX  
A technique for using different BEM entities on a single DOM node.
```html
<div class="header">
  <div class="search-form header__search-form"></div>
</div>
```
*Note*  
* Combine the behavior and styles of multiple entities without duplicating code.
* Create semantically new UI components based on existing ones.
   
    
    
    
*IMPORTANT TO READ!!! [Smashingmagazine](https://www.smashingmagazine.com/2016/06/battling-bem-extended-edition-common-problems-and-how-to-avoid-them/)*
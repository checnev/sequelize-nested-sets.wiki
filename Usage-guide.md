# Usage

## Moving, Creating node
### Making a root node
To make a root node
```javascript
const menu = Menu.build({ name: 'Main Menu' });
await menu.makeRoot();
```
The tree will look like this
```
— Main Menu
```

### Prepending a node as the first child of another node
To prepend a node as the first child of another node
```javascript
const productPage = Menu.build({ name: 'Product Page' });
await productPage.prependTo(menu);
```
The tree will look like this
```
— Main Menu
— — Product Page
```

### Appending a node as the last child of another node
To prepend a node as the last child of another node
```javascript
const faqPage= Menu.build({ name: 'FAQ Page' });
await faqPage.appendTo(menu);
```
The tree will look like this
```
— Main Menu
— — Product Page
— — FAQ Page
```

### Inserting a node before another node
To insert a node before another node
```javascript
const homePage = Menu.build({ name: 'Home Page' });
await homePage.insertBefore(productPage);
```
The tree will look like this
```
— Main Menu
— — Home Page
— — Product Page
— — FAQ Page
```

### Inserting a node after another node
To insert a node after another node
```javascript
const contactPage = Menu.build({ name: 'Contact Page' });
await contactPage.insertBefore(faqPage);
```
The tree will look like this
```
— Main Menu
— — Home Page
— — Product Page
— — FAQ Page
— — Contact Page
```

## Getting nodes
### Getting the root nodes
To get all the root nodes
```javascript
const roots = await Menu.roots();
```

### Getting the leaves nodes
To get all the leaves nodes
```javascript
const leaves = await Menu.leaves();
```
To get all the leaves of a node
```javascript
const menu = await Menu.findOne({ where: { name: 'Main Menu' } });
const leaves = await menu.leave();
```
### Getting children of a node
To get all the children of a node
```javascript
model.children([depth = null], [options = {}]);
```

```javascript
const menu = await Menu.findOne({ where: { name: 'Main Menu' } });
const children = await menu.children();
```
To get the first level children of a node
```javascript
const menu = await Menu.findOne({ where: { name: 'Main Menu' } });
const children = await menu.children(1);
```

To get the children by condition
```javascript
const menu = await Menu.findOne({ where: { name: 'Main Menu' } });
const children = await menu.children(null, { where: { name: 'FAQ Page' } });
```

### Getting parents of a node
To get all the parents of a node
```javascript
model.parents([depth = null], [options = {}]);
```

```javascript
const faqPage = await Menu.findOne({ where: { name: 'FAQ Page' } });
const parents = await faqPage.parents();
```
To get the first parent of a node
```javascript
const faqPage = await Menu.findOne({ where: { name: 'FAQ Page' } });
const parents = await faqPage.parents(1);
```

To get the parent by condition
```javascript
const faqPage = await Menu.findOne({ where: { name: 'FAQ Page' } });
const parents = await menu.parents(null, { where: { name: 'Main Menu' } });
```

### All methods see in [wiki](https://github.com/checnev/sequelize-nested-sets/wiki)
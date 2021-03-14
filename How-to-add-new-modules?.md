## Step 1
Create your module screen file in the screens folder.

## Step 2
Add your screen to the stack navigator in [_ApplicationsTabScreen.js_](https://github.com/junqili259/electric-eagles/blob/master/src/screens/tabs/ApplicationsTabScreen.js)

**Example**
```js
<Stack.Screen name="My Module Name" component={MyModuleScreen}/>
```
## Step 3
Add new module into the modules array in [_ApplicationsScreen.js_](https://github.com/junqili259/electric-eagles/blob/master/src/screens/ApplicationScreen.js)

**Example**
```js
const modules = [
{id: 1, value: "Schedule"},
{id: 2, value: "My Module Name"} // The value must be the same as the name you set in the stack navigator
]
```
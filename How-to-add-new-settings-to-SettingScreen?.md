For illustration purposes, we are going to add 'PasswordChange' setting as new settings.

## Step 1
Build your 'PasswordScreen.js' file inside the 'screens/settings' folder.

## Step 2
Go to 'SettingScreen.js' file and add the following {key, value} to 'data' array.

The words in 'value' must match with the 'name' in the 'ProfileTabScreen.js' file.

**Example**
```js
 const data = [
   {id: 1, value: "Permissions"},
   {id: 2, value: "Change Password"}
 ]
```

## Step 3
Navigate to 'ProfileTabScreen.js' and do the following;

 ### a. import the PasswordScreen file
```js
  import PasswordScreen from "../settings/PasswordScreen"
```
 ### b. add the PasswordScreen onto the Stack.Navigator
```js
  <Stack.Navigator headerMode="float" initialRouteName="Applications">
      <Stack.Screen name="Profile" component={ProfileScreen} options={{headerShown: false}}/>
      <Stack.Screen name="Setting" component={SettingScreen} options={{headerShown: false}} />
      <Stack.Screen name="Permissions" component={PermissionScreen} />
      <Stack.Screen name="Change Password" component={PasswordScreen} />
  </Stack.Navigator>
```






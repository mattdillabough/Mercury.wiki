# About
The following form components are meant for building forms within our application only and isn't for other use cases. The forms are built using [Formik](https://formik.org/) and [Yup](https://github.com/jquense/yup). 

# AppForm
The Form wrapper used to apply formik to its children. All form components must be within the AppForm component. 

**Example**
```jsx
<AppForm>
    <AppFormField/>
    <SubmitMessage/>
</AppForm>
```

**Author**: Jun Qi Li

# AppFormField
The input text field of the form. All props are inherited from [TextInput](https://reactnative.dev/docs/textinput).

**Example**
```jsx
<AppForm>
    <AppFormField 
        autoCapitalize="none"
        autoCorrect={false}
        icon="email"
        keyboardType="email-address"
        name="email"
        placeholder="Email Address"  
        textContentType="emailAddress" 
    />
</AppForm>
```

# ErrorMessage
# SubmitButton
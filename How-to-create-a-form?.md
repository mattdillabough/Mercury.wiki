## Step 1
Create a validation schema with [Yup](https://github.com/jquense/yup). Should be placed outside the functional component.

**Example**
```js
import * as Yup from 'yup';

const validationSchema = Yup.object().shape({
    myVariable: Yup.string()
        .required()           // Apply according to your needs, read Yup docs for more info
        .label("myVariable"), //
    myOtherVariable: Yup.string()
        .required()
        .label("myOtherVariable"),
});
```

## Step 2
Creating your AppForm

**Example**
```jsx
<AppForm
    initialValues={{
        myVariable: '',  //variables where user input is stored
        myOtherVariable: ''
    }}
    onSubmit={values => console.log(values)} // replace with your own function for handling form data upon submission.
    validationSchema={validationSchema}  // Place your validation schema you created in step 1 here.
>
... // Form components placed here, refer to step 3.
</AppForm>
```

## Step 3
Placing your input components inside AppForm. AppFormField is a modified TextInput component paired with formik.


```jsx
<AppForm
    initialValues={{
        myVariable: '', 
        myOtherVariable: ''
    }}
    onSubmit={values => console.log(values)} // replace with your own function for dealing with the form on submission.
    validationSchema={validationSchema}  // Place your validation schema you created in step 1 here.
>
    <AppFormField
        name="myVariable"   // The name must be the same as your variable name in initialValues for AppForm
        placeholder="YOUR_PLACEHOLDER_HERE"
    />
    <AppFormField
        name="myOtherVariable"
        placeholder="YOUR_PLACEHOLDER_HERE"
    />
    <SubmitButton title="Submit" />  // Custom form component for submitting form data
</AppForm>
```




**Formatting imports**
```js
import React from 'react'; // NPM libraries, React/React components
// Leave an empty line in between to separate the two                                     
import { Screen } from './components'; // Custom libraries/functions/components
```

**If you're using a color, import from colors.js to ensure centralization for color selection.**
```js
import colors from '/PATH/utils/colors.js';
```

**When creating new components, remember to export them in the src/components/index.js**
```js
export { default as Screen } from './Screen';
```
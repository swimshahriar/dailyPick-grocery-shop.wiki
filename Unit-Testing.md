### Introduction

For Unit Test, we will use **Jest** and **Enzyme**. Jest is a delightful JavaScript Testing Framework with a focus on simplicity. Enzyme is a JavaScript Testing utility for React that makes it easier to test your React Components' output. You can also manipulate, traverse, and in some ways simulate runtime given the output.

### Get Started

#### Installing

**Create-React-App** comes with preinstalled **jest** with configuration. So, we don't need to install or configure it. For installing **enzyme** we have to execute `npm i enzyme react-test-renderer enzyme-adapter-react-16` or `yarn add enzyme react-test-renderer enzyme-adapter-react-16`.

#### File structure

We can either create a file with `FileName.test.js` or create a folder named `__Test__`. If we use these two structures, then **jest** will automatically detect that file/folder as a test file/folder.

#### Writing a simple test

Let's write a test for `NavigationItems.js` file, which includes as it says **Navigation Links/Items**. First create a file named `NavigationItems.test.js`. Then we have to import **enzyme**, **enzyme-adapter-react-16**, **NavigationItems** and **NavigationItem**. Then we have to create `new adapter`.

```
import {configure, shallow} from 'enzyme';
import adapter from 'enzyme-adapter-react-16';

import NavigationItems from './NavigationItems';
import NavigationItem from './NavigationItem';

configure({adapter: new adapter});
```

Then we have to use `describe()` method to describe the test. Then also have to use `it()` method to write the actual test. `expect()` method tells what are we expecting from this test.

```
describe('<NavigationItems/>', () => {
    it('should render two <NavigationItem/> if not authenticated', () => {
        const wrapper = shallow(<NavigationItems/>);
        expect(wrapper.find(NavigationItem)).toHaveLength(2);
    })
})
```

#### Running Test

For running tests, we have to add a script in the `package.json`.

```
"scripts": {
    "test": "react-scripts test",
}
```

Then we have to execute `npm test` or `yarn test`. And it will run test script and show the result in the terminal.

**For more info please visit these websites.**

- [jestjs.io](https://jestjs.io/)
- [enzymejs.github.io](https://enzymejs.github.io/enzyme/docs/guides/jest.html)

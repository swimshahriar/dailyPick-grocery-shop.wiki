                                                        
The most popular way to combine words into a single string is by removing spaces between words. In coding we often remove the spaces between words because programs of different sorts reserve the space character for different purposes. Because the space character is reserved So we cannot use it to represent in coding that we express in our human language with multiple words. For example, the coding of “user login password” is not referenced in our code as user login password often. We do not do the following:

 <b> user login password <b> = TAD1234
 
### Coding Standerd :
There is no best way to combine words. The commonly used coding standard for combining words are camel case and pascal case.<br>
### Camel Case (camelCase):<br>
Camel case (stylized as camelCase; also known as camel caps or more formally as medial capitals) is the practice of writing phrases such that each word or abbreviation in the middle of the phrase begins with a capital letter, with no intervening spaces or punctuation.<br>
#### General: user login password <br>
#### Camel Case: userLoginPassword <br>
Camel case is a popular coding standard to combine words from a single concept. It uses as a convention in the variable declaration in many programming languages.<br>
**We will use Camel Case for Constant name and variable name.**<br>
example:
```
// constant
const studentId = 1;

// variable
let studentGrade = 'A';
```

### Pascal Case (PascalCase):
PascalCase is a naming convention in which the first letter of each word in a compound word is capitalized.
#### General: user login password <br>
#### Pascal Case: UserLoginPassword <br>
Pascal case is also a popular coding standard to combine words from a single concept. It uses as a convention in declaring classes in many programming languages.<br>
**We will use Pascal Case for Object name and component name.** <br/>
example:
```
// Student Object
const StudentObject = {
    id: 1,
    name: 'name of the student',
    email: 'student@email.com'
}

// functional component
const NavigationLinks = () => {
   return ;
}
```
### Indentation:
**We will use 4 spaces for indentation with K&R style [variant 1TBS (OTBS)].** <br/>
example:
```
const StudentGrade = (grade) => {
    if(grade >= 60) {
        return 'passed!';
    } else {
        return 'failed!';
    }
}
```

## Creation of the model

The Schema that we created will take two values:
* username -- must be unique and is required
* password -- is required

--------------------------------------------------------------------------------------------------

```Javascript
userSchema.pre("save", async function(next) {
    const user = this;      // this refers to the documnet being saved
    if(!user.isModified('password')) return next();

    try {
        const salt = await bcrypt.genSalt(10);
        const hashedPassword = await bcrypt.hash(user.password, salt);

        user.password = hashedPassword;
        next();
    }
    catch(err) {
        return next(err);
    }
})
````
The code here will run when we try to save anything in the database.
When we call the database instance for userSchema, it takes the copy of the document and saves it. If we try to modify that document instance at some point it will call the save operation mentioned above. If it pass the code mentioned above, then only it will go on to actually save the data in database.

```Javascript
const person = this;
```
This take the instance of the database and store in the person variable.

``` Javascript
if(!person.isModified('password'))  return next();
```
This is done to check if the password of the field has been modified in the instance that we created. If the password field is changed, then we have to create a new hash for that password. If not, then we will get out of this middleware and carry the task of next middleware.

```Javascript
const salt = await bcrypt.genSalt(10);
const hashedPassword = await bcrypt.hash(user.password, salt);
user.password = hashedPassword;
next();
```
If the password has been modified, we need to create a new hash password for new passed password. 
At first the salt is generated. Higher the value passed in the salt, more complex the password will be. But it will take more time to compute. So we need to choose the optimum value.
Then the hashed password is created. It will combine the salt and the password that was passed to create a hashed password.
Then the password that is saved in the database will be the hashed password.
Then we move to the next middleware.

--------------------------------------------------------------------------------------------------

When the user is trying to login to the account, then we would compare the password that is in the database and the password the user passed. For that:
```JavaScript```
userSchema.methods.comparePassword = async function(candidatePassword) {
    try {
        const isMatch = await bcrypt.compare(candidatePassword, this.password);
        console.log(isMatch);
        return isMatch;
    }
    catch(err) {
        cosnole.log(`Err: ${err}`);
        throw err;
    }
}
```

Here we pass the password that user passed and the instant of the user.
Here we can find which user the login person is trying to access by the code that will call this function. While calling this function from other file, it will identify the user on the basis of the username and find the document of the user at that particular instant which can then be accessed by this operator. Then 'this' operator will access the hashed password for that instance from the database.
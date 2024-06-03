## Creation of the model

The Schema that we created will take two values:
* username -- must be unique and is required
* password -- is required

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
```
## Proper Implementation of Authentication using JSON web token
### The code in this section is inside jwt.js file

When we try to access the protected route then we have to pass through the middleware. Then only we would be able to access the endpoint.
```Javascript
router.get("/homepage", jwtAuthMiddleware, (req, res) => {
....
}
```
Here to access the /homepage endpoint the code must first pass through the jwtAuthMiddleware middleware. If everything inside that middleware is passed, then we will get access to the content of the endpoint.

While accessing the code of the middleware jwtAuthMiddleware, the required thing that we need is value of the token that we are accessing from the cookies. We can temporarily store the token in the database. But we are using the concept of cookie in here.

```Javascript
const authorization = `Bearer ${req.cookies.token}`;
```
Here we will be using the Bearer token. The bearer token will have the format as
Bearer Token_value

Above code will ensure the format that we need.
```Javascript
if (!authorization || !authorization.startsWith('Bearer ')) {
   return res.status(401).json({ error: "Invalid token passed from jwtAuth" });
}
```
Here in case the token is not passed or the format of the token is not as the bearer token, we would deny the token and pass the error message.

```Javascript
const token = authorization.split(' ')[1];
```
We split the token by the ' ' i.e space. This will return the list of two elements. We take the second element of the list which will be the value of the token.

```Javascript
if (!token) {
   return res.status(401).json({ err: "User not authorized" });
}
```
If the token is not passed, the ser will not get the authorization.

```Javascript
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```
Now, we need to verify if the token passed is valid or not. 
For that we need to decode the token where the parameter passed are token and the Secret Key which we use while generating the token.

```Javascript
req.user = decoded;
```
This decoded data will then be appended with the request that is sent by the user.
Here we can use req.Endoded or any keyword we like.
We are creating a new key inside of the request and then adding the decoded value of the token in here.
This step will make the user information available in the request object for the upcoming middleware and the routes.

The decoded payload will be the object with the information that we provided to create the token at the first place.
Then we move to the next middleware or the end route.

---------------------------------------------------------------------------------------------------------

There may be the case we try to access the route but we don't have the token to access the route. 
Then for that case, we would have to generate a new token for that request. It is because the token expires after certain amount of time.
```JavaScript
const generateToken = (userData) => {
    return jwt.sign({userData}, process.env.JWT_SECRET, { expiresIn: 30000 });
}
```
Here we generate the token with the help of jwt.sign() function. 
To generate the token we pass the information that is needed for the token to be generated.
Here we are using id and username as the payload for the generation of the token.
We are using the generateToken() function in the route:
```JS
router.post("/loginToMainPage", async (req, res) => {
..
..
const payload = {
    id: user.id,
    username : user.username,
}
console.log("token1Error")
const token = generateToken(payload);
..
..
}
```

On the basis of the payload that we provided and the Secret key we create a token. 
We can also provide the expiry time of the token from the point it was created in terms of seconds.

-------------------------------------------------------------------------------------------------------

How exactly the token generated and verified

```JavaScript
{
  id: '12345',
  username: 'john_doe',
}
```

At first while generating the token, we pass the id and username. 
On the basis of this data, jwt.sign() function will generate the token taking the Secret key and above data as the input. 
This token then will get stored in the cookie to be accessed later while other protected routes are accessed.

While accessing the protected routes, we use jwt.verify() function which will take the token and the Secret key as an input.
If the correct token and the Secret key is provided, then the exact information can be accessed back in the variable decoded as
```JavaScript
{
  id: '12345',
  username: 'john_doe',
}
```
After the verification the endpoint of the protected routes is accessed.
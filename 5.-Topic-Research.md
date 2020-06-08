# Topic Research Team Assignment

The topic i've chosen for back-end development team assignment is **_"Hash the passwords you store in the database"_**. I've chosen this topic cause i will partially focus on the sign in/login flow of the application. So i thought this topic matched the feature i have to make pretty good.

### What is hashing and what is it used for?

Hashing is used for database and user information security, you can use it to. 'hide' the data of a certain field. For example: if you'd upload a password the way the person fills it in, it would look like: `password: "Test123"`. But when you hash your passwords it would look like: `password: SF@$#FDA$Y` 

Hashing is a one-way function. Meaning if you hash something, there is no way to convert it back. For example, if you would hash a password 111 with an algorithm that produces a product of 333 and store that hash in the database, in case of a data leak, the attacker cannot convert it back to your original password.

## Hashing packages

There are a few different packages that can be used to has passwords in nodeJS.

### bcrypt

### scrypt

### password-hash-and-salt
***




### Resources:
* Spukas, L. (2020, 9 februari). Securing and Storing Passwords. Geraadpleegd op 8 juni 2020, van https://dev.to/spukas/securing-and-storing-passwords-72f


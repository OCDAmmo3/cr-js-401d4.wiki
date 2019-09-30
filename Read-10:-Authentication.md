This is honestly one of the biggest things that's been holding me back from feeling like a full developer - username and password authentication. You can't go to any websites anymore without logging in at least being an option. Most websites it's a *requirement*. It's not as easy as just storing their information though. That leads to security issues that nobody wants. This jumps into a lot of new territory for myself, wherein we have to use encryption to store things, so that people can't just read back a username and password from the database were it to be hacked. You can end up with JWT (JSON Web Tokens) that turn this:

    {
    "alg": "HS256",
    "typ": "JWT"
    }
    {
    "sub": "1234567898",
    "name": "John Doe",
    "admin": true
    }
    HMACSHA256{
    based64UrlEncode(header) + *.* +
    based64UrlEncode(payload),
    secret)
    }

into a big jumbled mess like this:

 
 
 
 qrgiYAFIHwrighadsivhEIOPjJERGIoaiornS.OIGNiognajrkengIUGNrguSIGUNgu948TvjNRugnJG9j9E8FJ98j.8J9898JFIevjiefjO4IFJ9FIJDIJ

Thus making it nearly impossible to be read back. So each time a password is submitted, the website isn't comparing the text, it's just encrypting the password put in and checking if that encrypted text matches the encrypted text before it.
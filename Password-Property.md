# Password

A `string` value that contains the user profile password for the currently logged in user.

*I'm aware of the security implication of storing this value in plain text. The risk is increased when the password is stored in plain text inside a script file (though there are solutions to this). I have created a branch that uses a `pscredential` object in place of the username and password `string` variables but this is currently not as complete as `master`. If you have strong feelings, one way or the other about using plain text credentials stored in memory like this, please let me know.*
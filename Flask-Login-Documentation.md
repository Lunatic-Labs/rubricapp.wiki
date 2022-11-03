[Flask Login:](https://flask-login.readthedocs.io/en/latest/) Flask Login just provides Flask with a system of user system management. It handles the tasks of logging in, logging out, and remembering the users' sessions over long periods of time.

There are things that Flask Login will allow us to do and there are things that Flask Login will not allow us to do.

Flask Login will allow us to store active users' IDs and allow us to easily let the users login and out. It will also allow us to restrict the view to the users who are logged in and logged out. Flask Login also allows us to handle the remember me function. It allows us to also protect the users' sessions from cookie thieves.

Flask Login does not however impose a particular database or storage method on us. We are entirely responsible for how the users are loaded. It also doesn't restrict us to just using usernames, passwords, OpenIDs, or any other methods of authentication. Flask Login also does not handle any sort of permissions beyond logged in and logged out. It finally also doesn't handle account registration and account recovery.

To get Flask Login installed on one's laptop/desktop, we would need to type the code below into the command prompt whether it be windows or mac (obviously there are going to be differences when coding on mac and when coding on windows).
```

$ pip install flask-login

```

One thing to keep in mind with flask login is that it already comes with the flask library, however, if you need just flask login, then you can install it through the command prompt with the code above.

Besides what was previously mentioned on some of the things that Flask Login can do, there are still many features not mentioned.

A key aspect of the Flask Login tool is the Flask Login Manager class. What the Flask Login Manager class does is that it contains the code for one's application and Flask Login to work together.

To set up the Flask Login Manager class, the code you need to write is:
```

from flask_login import LoginManager
login_manger = LoginManager()

```

Once you set it up, all one needs to do to configure the Login Manager Class is to use the code below.
```
login_manager.init_app(app)
```

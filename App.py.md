## Modules used:
<details>

- flask and bootstrap
- wtforms
- sqlalchemy
- werkzeug security

- Selenium (referred as filelock)
- os
- subprocess

- shutil
- openpyxl
- datetime
- uuid

- json
- sys
- fpdf

- django (platform)
- django safestring
- django template
- json (for django)
- smtplib
- email.message
- concurrent.futures
</details>

# 				main code:

## Instantiations:
### Lines 37-51: Django initialization to set page directories.

```
register = Library()



# file directory
# requirement of two arguments: file address of app.py and fire address of root directory.
files_dir = None
if len(sys.argv) > 1:
    files_dir = sys.argv[1]
elif platform.node() in ['rubric.cs.uiowa.edu', 'rubric-dev.cs.uiowa.edu']:
    files_dir = "/var/www/wsgi-scripts/rubric"
else:
    print(
        "Requires argument: path to put files and database (suggestion is `pwd` when already in directory containing app.py)")
    sys.exit(1)
```
This portion of the code sets the main directory for the app to the current directory (The first argument aka argv[1]). A dot is mainly used to refer to the current directory being used. Otherwise, it will inform the end-user on how to set an instantiation.

### Lines 53-66: Flask initialization and sqlalchemy database deployment.

```
app = Flask(__name__)
app.config['SECRET_KEY'] = 'Thisissupposedtobesecret!'
if platform.node() in ['rubric.cs.uiowa.edu', 'rubric-dev.cs.uiowa.edu']:
    dbpass = None
    with open ("{}/dbpass".format(files_dir), 'r') as f:
        dbpass = f.readline().rstrip()

    dbuser = None
    with open ("{}/dbuser".format(files_dir), 'r') as f:
        dbuser = f.readline().rstrip()

    app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql://{0}:{1}@127.0.0.1/rubric'.format(dbuser, dbpass)
else:
    app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///{}/account.db'.format(files_dir)
```
This is the main Flask instantiation call. It will write the database location for SqlAlchemy and place it in the proper directory. It can work with both MySQL and SQLite.

### Lines 68-144: Database migration specifics.

```
bootstrap = Bootstrap(app)
db = SQLAlchemy(app)
login_manager = LoginManager()
login_manager.init_app(app)
login_manager.login_view = 'login'
```
This initializes Bootstrap, SQLAlchemy, and the login_manager services.

```
class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    #use username or email to login
    username = db.Column(db.String(30), unique=True, nullable=False)
    email = db.Column(db.String(255), unique=True, nullable=False)
    password = db.Column(db.String(80), nullable=False)
    #role in university; ex. instructor or ta
    role = db.Column(db.String(20), nullable=True)
    University = db.Column(db.String(255), nullable=True)
    #self introduction
    description = db.Column(db.String(255), nullable=True)
```
These are the migration definitions for the User table.

```
class Permission(UserMixin, db.Model):
    #project_id is made up with projectname, owner, shareto
    project_id = db.Column(db.String(255), primary_key=True)
    owner = db.Column(db.String(30), nullable=False)
    shareTo = db.Column(db.String(30), nullable=False)
    #project is project name
    project = db.Column(db.String(150), nullable=False)
    status = db.Column(db.String(50), nullable=False)
```
These are the migration definitions for the Permission table.

```
class Project(UserMixin, db.Model):
    project_name = db.Column(db.String(150), primary_key=True)
    owner = db.Column(db.String(30), primary_key=True)
    project_status = db.Column(db.String(50), nullable=False)
    description = db.Column(db.String(255), nullable=True)
```
These are the migration definitions for the Project table.

```
class Evaluation(UserMixin, db.Model):
    #sharer of project can also create evaluation (or not allowed); still undecided
    eva_name = db.Column(db.String(150), primary_key=True)
    project_name = db.Column(db.String(150), primary_key=True)
    project_owner = db.Column(db.String(30), primary_key=True)
    owner = db.Column(db.String(30), nullable=False)
    description = db.Column(db.String(255), nullable=True)
    last_edit = db.Column(db.String(30), nullable=True)
```
These are the migration definitions for the Evaluation table.

```
# not using this table right now
# designed to send messages among users
class Notification(UserMixin, db.Model):
    notification_id = db.Column(db.Integer, primary_key=True)
    from_user = db.Column(db.String(30), nullable=False)
    to_user = db.Column(db.String(50), nullable=False)
    message_type = db.Column(db.String(50), nullable=False)
    message_content = db.Column(db.String(255), nullable=True)
    status = db.Column(db.String(50), nullable=False)
    time = db.Column(db.String(50), nullable=False)
    appendix = db.Column(db.String(255), nullable=True)
```
These are the migration definitions for the Notification table. Will probably remain unused.

```
# besides uploading rubric, we also offer default rubric
class DefaultRubric(UserMixin, db.Model):
    json_name = db.Column(db.String(150), primary_key=True)
    json_description = db.Column(db.String(500), nullable=True)
    json_owner = db.Column(db.String(30), nullable=True)
```
These are the migration definitions for the DefaultRubric table. This seems to be a sample rubric structure.

```
# sending emails usually takes a long time; this table record information of the process of email sending
class EmailSendingRecord(UserMixin, db.Model):
    project_name = db.Column(db.String(150), primary_key=True)
    project_owner = db.Column(db.String(30), primary_key=True)
    eva_name = db.Column(db.String(150), primary_key=True)
    num_of_tasks = db.Column(db.Integer, nullable=True)
    num_of_finished_tasks = db.Column(db.Integer, nullable=True)
```
These are the migration definitions for the EmailSendingRecord table. Exists to keep track of emails sent.

### Lines 149-152: Setting base directory for pages.

```
# SET THE BASE DIRECTORY
os.chdir(files_dir)
base_directory = os.getcwd()
home_directory = base_directory
base_directory = base_directory + "/users"
```
These lines set up the base directory to host the website. This directory will be used as a base to reference other folders and files inside the directory.

### Lines 156-174: Login manager setup.

```
# login manager is a extension library for login system including login_required
# login_required
@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))
```
The call for login_manager's user_loader function is followed by a function that queries the current user's id.

```
class LoginForm(FlaskForm):
    email = StringField('Email', validators=[validators.InputRequired(), validators.Email(message='Invalid email'), validators.Length(max=255)])
    password = PasswordField('Password', validators=[validators.InputRequired(), validators.Length(min=8, max=80)])
    remember = BooleanField('Remember me')
```
A class definition for the login form.

```
class RegisterForm(FlaskForm):
    email = StringField('Email', validators=[validators.InputRequired(), validators.Email(message='Invalid email'), validators.Length(max=255)])
    password = PasswordField('Password', validators=[validators.InputRequired(), validators.Length(min=8, max=80), validators.EqualTo('checkpassword', message='Passwords must match')], description="password size between 8-80")
    checkpassword = PasswordField('Check Password', validators=[validators.InputRequired(), validators.Length(min=8, max=80)], description="write password again")
```
A class definition for the registration form. Note the use of the previously defined validators to sanitize input.


```
@register.filter(is_safe=True)
def js(obj):
    return mark_safe(json.dumps(obj))
```
A call to sanitize the input received as JSON files.

### Lines 179-252: Validator setup and validation cases.
### Lines 256-261: Roster and Rubric form validator setup.
### Lines 265-291: Messaging setup with methods.

## Pages:
### Lines 296-298: The main home page.
### Lines 302-321: The login page.
### Lines 324-348: The sign-up page.
### Lines 352-363: The instructor dashboard page.
### Lines 366-394: Rubric management page: private.
### Lines 398-489: Rubric management page: public.
### Lines 492-511: Project page for group management?

## CRUD operations:
### Lines 514-543: Evaluation CRUD Delete.
### Lines 546-574: Project CRUD Delete.
### Lines 577-596: Permission CRUD Update.
### Lines 599-635: Permission CRUD Create.
### Lines 638-671: Project CRUD Read (instructor view).
### Lines 674-806: Project CRUD Create.
### Lines 809-936: Project CRUD Create (By share name).
### Lines 939-1053: Project CRUD Create (By share name and owner).
### Lines 1055-1067: Project CRUD Read (Load).
### Lines 1069-1133: Evaluation CRUD Create.

## Other operations:
### Lines 1136-1270: Jump to evaluation page.
### Lines 1273-1277: dumper function definition.
### Lines 1278-1404: Receive evaluations.
### Lines 1407-1479: Commit evaluation.
### Lines 1481-1515: Commit attendance.
### Lines 1517-1553: Download Page.
### Lines 1557-1612: Command to download xlsx/html file.
### Lines 1614-1619: Download Rubric.
### Lines 1622-1703: Send Email.
### Lines 1708-1747: Send mail collectivelly to students.
### Lines 1754-1769: Message reading Page.
### Lines 1772-1802: Search Project.
### Lines 1805-1877: Search Account.
### Lines 1880-1895: Notification system.
### Lines 1898-1901: Main Student Dashborad page.
### Lines 1904-1908: Logout system.

## Function definitions:

## Modules used:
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


# 				main code:

## Classes:
### Lines 37-51: Django initialization to set page directories.
### Lines 53-66: Flask initialization and sqlalchemy database deployment
### Lines 68-144: Database migration specifics.
### Lines 149-152: Setting base directory for pages.
### Lines 156-174: Login manager setup.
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

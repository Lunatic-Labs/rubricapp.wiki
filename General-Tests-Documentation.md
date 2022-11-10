**UNIT TESTS:**

[New Row Generator Test:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/new_row_generator_Tests.py) The new row generator test allows us to check if we can create a new row for the rubric while circumventing the UI.

[Create Test Project Test:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/createTestProject.py) The Create Test Project test allows us to check if we can create a test project and test rubric while circumventing the UI as we are testing the individual functions.

[Import Sys Code:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/import%20sys.py) This allows us to import the necessary systems, libraries, and other tools while circumventing the UI so that we can run the other tests Luis and Jeremy created.

[Runnig Unit Tests Test:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/runningUnitTests.py) This allows us just to run all of the tests that Jeremy and Luis have created before we change it to fit the modularization that Daniel has done. 

[Select Column by Name Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/select_column_by_name_Tests.py) This allows us to go and select each individual column by its name while not going through the UI.

[Select Index By Group Eva Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/select_index_by_group_eva_Tests.py) This allows to go and select each individual evaluation as pseudo students while circumventing the UI.

[Select Index By Group Eva Owner Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/select_index_by_group_eva_owner_Tests.py) This allows us to go and select each individual evaluation as pseudo instructors while not having to go through the UI.

[Select Index By Group Eva Owner Date Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/select_index_by_group_eva_owner_date_Tests.py) This allows us to be pseudo instructors and access evaluations on a specific day while going around the UI.

[Select Students by Group Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/test_select_students_by_group.py) This allows us to check if we can select each group and each student in each specific group.

[Test Get Students by Group Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/test_get_students_by_group.py) This allows us to check if we can get individual students from each group.

[Select Map By Index Tests:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/select_map_by_index_Tests.py) This just allows us to access the rubric while bypassing the UI.

[New Map Generator Test:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/test_new_map_generator.py) This allows us to test if we can create a new rubric.

[Select Row by Group ID Test:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/test_select_row_by_group_id.py) This allows us to see if we can select each row by each individual group while bypassing the UI.

[Select Row by Index Test:](https://github.com/Lunatic-Labs/rubricapp/blob/unittests/unittests/test_select_row_by_index.py) This allows us to check if we can select each individual row by its index.

**Flask Tests/PyTests:**

[Flask Tests Notes:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/tests_notes.txt) This gives us a basic overview on why there is the header in the tests.

[ConfTest:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/conftest.py) This test just configures the environment so we can run the Flask tests while not going through the UI.

[Index Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_index.py) This test helps us check if we can access the home page of the ELIPSS SkillBuilder website while not going through the UI.

[Instructor Dashboard Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_instructor.py) This allows us to check if we can get through the instructor dashboard while bypassing the UI and having to create an account.

[Instructor Project Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_instructor_project.py) This allows us to check if we can log in as a pseudo instructor.

[Login Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_login.py)This test allows us on the Back-End team to check if we can log in while circumventing the UI.

[Sign-Up Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_signup.py) This test allows us, the Back-End team, to check whether we can or can not sign up/create an account while circumventing the UI.

[Create Project Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_create_project.py) These test(s) use GETs and POSTs (when applicable) to the '/create_project' route to check the proper behavior of the @create_project route. 

[Project Profile Jump-Tool Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_project_profile_jumptool.py) These test(s) use GETs and POSTs (when applicable) to the '/project_profile_jumptool' route to check the proper behavior of the @project_profile_jumptool route. 

[Search Account Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_search_account.py) These test(s) use GETs and POSTs (when applicable) to the '/search_account' route to check the proper behavior of the search_account route. 

[Toolbar Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_toolbar.py) This test uses GETs to the routes that the toolbar appears in. Each route that contains the toolbar is listed in the array "routes".behavior of the @instructor_project route. The words/phrases asserted below are what the toolbar contains. 

[Copy Rubric Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_copy_rubric.py)This file (test_copy_rubric.py) contains the functional test(s) for the '/account/success' route. These test(s) use GETs and POSTs (when applicable) to the '/account/success' route to check the proper behavior of the @login route.

[Load Project Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_load_project.py) This file (test_load_project.py) contains the functional test(s) for the '/load_project/<string:project_id>/<string:msg>' route. These test(s) use GETs and POSTs (when applicable) to the '/load_project/<string:project_id>/<string:msg>' route to check the proper behavior of the '/load_project/<string:project_id>/<string:msg>' route.

[Manage Projects Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_manage_projects.py) This file (test_manage_projects.py) contains the functional test(s) for the '/project_profile/<string:project_id>/<string:msg>' route. These test(s) use GETs and POSTs (when applicable) to the '/login' route to check the proper behavior of the @login route.

[Search Project Test:](https://github.com/Lunatic-Labs/rubricapp/blob/evantesting/tests/functional/test_search_project.py) This file (test_search_account.py) contains the functional test(s) for the '/search_project' route. These test(s) use GETs and POSTs (when applicable) to the '/search_account' route to check the proper behavior of the search_project route.
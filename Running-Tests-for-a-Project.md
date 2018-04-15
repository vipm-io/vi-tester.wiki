Open the VI Tester example project located at:

> \examples\JKI\VI Tester\VI Tester Example.lvproj

The example project, shown below contains two TestCase classes:

![VI_Tester___Example_Project.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232224182.png)

Expand the "Merge Errors TestCase.lvclass" class in the tree to show the class members. You will find several member VIs whose names all begin with "test" -- these are unit tests that validate functionality of the "Merge Errors" VI that ships with LabVIEW. We'll look at these later. Now, let's run all the tests.

Launch the VI Tester user interface by selecting Tools >VI Tester > Test VIs... from the menubar of the Project Explorer window. VI Tester will then inspect the project for all unit tests and show them in the Test Hierarchy window, as shown below.

![VI_Tester___Example_Project_Tests_in_VI_Tester.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232225292_thumb.png)

Press the 'Run All Tests' button to run all of the unit tests.

![Run_All_Tests.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232224929.png)

This will run all of the tests, showing the results.

![All_Tests_Have_Run.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232225260_thumb.png)

The following glyphs are used to show the status of each test:

- ![Glyph___Test_Pass.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232225583.png) - Test Passed
- ![Glyph___Test_Fail.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232225578.png) - Test Failed
- ![Glyph___Test_Skipped.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232225586.png) - Test Skipped
- ![Glyph___Test_Not_Run.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232225643.png) - Test Not Run

You can double-click any of the tests, to open it. Double-click on the "test no error in" test in the "Merge Errors TestCase". This will open "Merge Errors TestCase.lvclass:test no error in.vi", as shown below:

![Open_Test_Case_VI.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232302492_thumb.png)

You can see that the "Enabled" frame of the Diagram Disable Structure calls "TestCase.lvclass:skip.vi" -- this is why the test shows the Test Skipped (Glyph___Test_Skipped.png) icon in VI Tester. Enable the other frame of the Diagram Disable Structure, as shown below:

![Enable_Test.png](https://content.invisioncic.com/u280712/monthly_01_2009/post-7-1232243414_thumb.png)

The re-run the test to see that it is no longer skipped.
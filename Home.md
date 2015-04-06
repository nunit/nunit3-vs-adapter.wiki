###NUnit 3.0 Test Adapter for Visual Studio

The NUnit 3.0 Test Adapter allows you to run NUnit 3.0 tests inside Visual Studio. This is a new adapter, based partly on the code of the original NUnit Test Adapter, but modified to work with NUnit 3.0.

It is not possible to run NUnit 2.x tests using this adapter. Use the original adapter for that purpose. If you need to work with projects using NUnit 2.x and other projects using NUnit 3.0, you may install both versions of the adapter.

The current 3.0 Beta release is designed to work with Visual Studio 2012, 2013 and 2015. Some features are not available under VS2012 RTM.

Releases of Visual Studio prior to VS 2012 did not have the ability to directly run tests built with Open Source testing frameworks like NUnit.

####Installation
<!-- NuGet package is not yet available -->
<!--
There are two ways of installing the adapter within Visual Studio. See Note 1 below for info on how to choose.

 * Use the Extension Manager
 * Add it as a Nuget package to your solution. (Requires VS 2012 Update 1 or later)

#####Installing With the Extension Manager
-->
To install the NUnit Test Adapter using the Extension Manager, follow these steps:

1. From within Visual Studio, select Tools | Extension Manager.
2. In the left panel of the Extension Manager, select Online Extensions
3. Locate (search for) the NUnit 3.0 Test Adapter in the center panel and highlight it.
4. Click 'Download' and follow the instructions.

Use the Extension Manager to ensure that the NUnit 3.0 Test Adapter is enabled.
<!---
#####Installing the Nuget Package

To add it is a Nuget package, you must have an active solution, then follow these steps:

1. From Tools menu, use Library Package Manager and select Manage NuGet packages for solution
2. In the left panel, select Online
3. Locate (search for) NUnit 3.0 Test Adapter in the center panel and highlight it
4. You will find two packages, one without framework and one with framework. See note 2 below for which to choose.
5. Click 'Install'
6. In the "Select Projects" dialog, you need to select at least one project to add the adapter to, see notes below.

#####Notes

#####Note 1: How to choose between Extension and NuGet package

The Extension will apply to Visual Studio itself, and will work for all projects you use. All users of your solution need to install the Extension. If you use TFS Build you must also install the extension to the build system there.

The NuGet Package will apply to the solution, and will work for any other user too, as it follows the solution, but requires the user to have Update 1 or above. It will also work for any TFS2012 Update 1 or above server build, including TF Service and requires no further installation.

#####Note 2: Choosing NuGet package

The adapter packages come with and without the NUnit framework. If you have only one test project you can choose the one with framework, that saves you from having to install both the NUnit package and the Adapter package. If you have multiple test projects you need to install the NUnit framework for all of these, but only one of these need the adapter, then choose the adapter package without framework. Installing the adapter for multiple projects will do no harm.

#####Note 3: Choosing both

This will work, but the Nuget package will be ignored. Since this can be confusing, we don't advise it.
--->

####Usage

In preparation for using the test adapter, make sure that the Unit Test Explorer is shown in your window. If you don't see it, use the menu ( Test | Windows | Test Explorer ) to show it and position the window where you would like it within Visual Studio.

[[images/nunitTestAdapter.png]]

When you initially open a solution, no tests will be displayed. After compiling the assemblies in the solution, Visual Studio will interact with the NUnit Test Adapter to discover tests and a list of them will be shown in the Test Explorer.

Click on Run All in the Test Explorer to run all the tests. You may also select one or more tests in the list and run them by right-clicking and using the context menu. The context menu also contains entries for debugging tests and for navigating to the source code of a test.

Tests may be grouped by Duration and Outcome under VS2012 RTM and also by Traits and Project using Update 1, and Class using Update 2.  NUnit translates any Categories and Properties used on your tests to Visual Studio as Traits.

Tests may be filtered in Visual Studio under Update 1 by Trait, Project, Error Message, File Path, Fully Qualified Name, Output and Outcome. Use the search edit box at the top of the list of tests to specify a filter.

Tests may be organized by play lists in Visual Studio under Update 2. Playlists are more or less equal to the old test lists from VS 2010.

Parameterized tests will show up as separate test cases for each set of parameters.

####Known Problems

1. There is no test status in Visual Studio corresponding to NUnit's Inconclusive result, so tests with this result are reported as Not Run. Click on the individual test to see the result.

2. Grouping by fixture is not yet available.in Visual Studio.

3. Theories are reported as individual cases, rather as a single unit.

4. Startup performance is substantially improved but is still slower than using NUnit directly.

5. A NuGet package is not yet available.

<!---
5. A VSIX adapter of older version will be used regardless of version of NuGet adapter.

Workaround: Make sure you have upgraded VSIX adapter to latest version, or uninstalled it if you have the NuGet adapter in a solution. The adapter will output its version number in the Output window under Tests.

###Issues with other tools

 * Versions of Resharper earlier than the 8.2 version has an issue with the NuGet adapter, which will prevent NUnit tests from running. Make sure you have updated Reshaper to at version 8.2.
--->

####Further information

For more information see the blogs by <a href="http://nunit.com/blogs/" title="Charlie Poole">Charlie Poole</a> and <a href="http://geekswithblogs.net/terje/Default.aspx">Terje Sandstrom</a> 

The MSDN ALM blog post series on _How to Manage Unit Tests in Visual Studio 2012 Update 1_ is useful for later versions as well:

 * <a href="http://blogs.msdn.com/b/visualstudioalm/archive/2012/11/09/how-to-manage-unit-tests-in-visual-studio-2012-update-1-part-1-using-traits-in-the-unit-test-explorer.aspx">Part 1–Using Traits in the Unit Test Explorer</a>

 * <a href="http://blogs.msdn.com/b/visualstudioalm/archive/2012/11/20/part-2-using-traits-with-different-test-frameworks-in-the-unit-test-explorer.aspx">Part 2–Using Traits with different test frameworks in the Unit Test Explorer</a>

 * <a href="http://blogs.msdn.com/b/visualstudioalm/archive/2013/06/11/part-3-unit-testing-with-traits-and-code-coverage-in-visual-studio-2012-using-the-tfs-build-and-the-new-nuget-adapter-approach.aspx">Part 3: Unit testing with Traits and code coverage in Visual Studio 2012 using the TFS Build</a>

####Reporting Problems

Bugs should be reported using the <a href="https://github.com/nunit/nunit3-vs-adapter/issues">issue tracker</a> on Github.


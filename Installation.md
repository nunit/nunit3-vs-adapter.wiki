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

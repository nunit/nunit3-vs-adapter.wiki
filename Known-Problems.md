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


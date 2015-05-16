#####NUnit 3.0 Test Adapter for Visual Studio - Version 3.0 CTP 2 - May 16, 2015

#####Features

 * The adapter now uses the new nunit.core.engine to load and run tests, eliminating adhoc code that worked directly with the framework. This will allow us to much greater flexibility in the future.

 * The adapter has been upgraded to use the beta-2 release of the NUnit core engine. Because the API has changed from beta-1, the adapter can only run tests built against the beta-2 release of NUnit.

#####Resolved Issues

 * 13 Adapter will not load as a NuGet package
 * 17 Can't read app.config settings within test methods
 * 18 Separate NUnit3TestDemo from NUnitTestAdapter solution
 * 19 Use core engine
 * 20 Upgrade NUnit to beta-2

#####NUnit 3.0 Test Adapter for Visual Studio - Version 3.0 CTP 1 - April 6, 2015

#####Features

 * Initial release of the test adapter using NUnit 3.0. Note that the adapter may <b>not</b> be used to run tests written against earlier versions of NUnit. The original adapter is still available for that purpose and both adapters may be installed if necessary.

#####Earlier Releases

 * Release Notes for <a href="http://www.nunit.org/?p=vsTestAdapterReleaseNotes&r=2.6.4">earlier versions of the adapter</a>


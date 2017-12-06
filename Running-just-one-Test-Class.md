Originally found: <https://dzone.com/articles/gradle-goodness-running-single>
In order to run just one test class in order to speed up development and testing, run:
https://dzone.com/articles/gradle-goodness-running-single
`gradlew -DphantomJsTest.single=FlowSpecs phantomJsTest`

This will run just the test class FlowSpecs.
Or if you want to run it with ChromeTest:
gradlew -DchromeTest.single=FlowSpecs chromeTest
But this method also allows you to run a group of tests as the test class name is interpreted as a wild card.
So: gradlew -DchromeTest.single=Fl chromeTest
Will run all test classes starting with "Fl"
That's interesting
For instance: if you want to make a test suite for smoke testing, you could create test class wrappers like this:
class SmokeFlowSpecs extends FlowSpecs { }
class SmokeClass2Specss extends Class2Specs { }
class SmokeClass3Specss extends Class3Specs { }
Now you can: gradlew -DchromeTest.single=Smoke chromeTest
and all your wrapped smoke test classes are run, using your actual test classes.
Now you have one code base, which you now can combine into test suites like: integration, regression, smoke, broken up by functional area etc.
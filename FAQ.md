### VI Tester is a great idea. How did JKI come up with it?
VI Tester is based on the industry standard [xUnit](http://en.wikipedia.org/wiki/XUnit) software test architecture that is used in many other programming languages -- this architecture is very flexible and powerful, but also very easy for beginners to learn. So, we can't take credit for inventing the architecture, only for making it available to LabVIEW users.

### Why do I need to write software to test my software?
If there are problems (a.k.a bugs) with your software, it's best to know before you ship your software. Unit testing is a great way to validate that the software functions, before it ships. And, unit tests are a great way to capture and communicate software requirements -- if you want to know how a VI is supposed to work, just look at its unit test as an example. Also, if you break functionality in your software, you want to know right away, so that you can make good educated guesses as to which recent changes broke your software. The more time that passes from when the software is broken and when you realize it's broken, the harder it is to find the source of the problem.

### I see that VI Tester uses LVOOP to create tests, does VI Tester test VIs that are not in classes?
VI Tester is designed to test VIs. Your test methods must be members of a TestCase class but your test methods can (and should) call project VIs (that do not need to be LVOOP class members). In the example project that ships with VI Tester, we demonstrate how to test the 'Merge Errors.vi' which is standard VI that is located on the 'Dialog and User Interface' palette in LabVIEW. For more information on how to write tests, watch the tutorial video [here](http://forums.jki.net/topic/979-creating-new-tests/).

### Can I use VI Tester to test my hardware?
We guess you could, but you'd be better off using a tool like [NI TestStand](http://www.ni.com/teststand/), which was designed for testing hardware.

### How do I create new tests?
[There's a great tutorial video here](http://forums.jkisoft.com/index.php?showtopic=979)

### How do I debug tests?
[There's a great tutorial video here](http://forums.jki.net/topic/980-debugging-tests/).

### What's on the future roadmap for VI Tester?
See [here](http://forums.jkisoft.com/index.php?showtopic=986).

### Where can I learn more about testing software?
There are a lot of books, websites, and other resources related to software testing.

Here are a few links:

Wikipedia:

- [xUnit](http://en.wikipedia.org/wiki/XUnit)
- [Unit testing](http://en.wikipedia.org/wiki/Unit_testing)
- [Software testing](http://en.wikipedia.org/wiki/Software_testing)
- [Test-driven development](http://en.wikipedia.org/wiki/Test-driven_development)
- [Extreme programming](http://en.wikipedia.org/wiki/Extreme_programming)

Books:

- [Amazon.com Search for "Unit Testing"](http://www.amazon.com/s/ref=nb_ss_gw_0_9?url=search-alias%3Daps&field-keywords=unit+testing&x=0&y=0&sprefix=unit+test)
- [Amazon.com Search for "Software Testing"](http://www.amazon.com/s/ref=nb_ss_gw?url=search-alias%3Daps&field-keywords=software+testing&x=0&y=0)

## Installation

In order to get the test suite up and running you need to jave [NodeJS](https://nodejs.org/en/) installed on your computer, if this isn't the case then go ahead and click on the link. Else feel free to proceed with this how-to.  

The next thing you wan't to do is to open **visual studio** open the extension manager, **Tools > Extensions and Updates** 
and install the following packages
- Chutzpah test runner context menu extension
- Chutzpah test adapter for the Test Explore
- Jasmine Snippet Pack

![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/extensions.PNG)

The last thing you need to do in order to get the test suite working is to restore the `npm` packages, it can be done through the terminal with `<path_to_the_roject>\OpenCasemanger` and then run the command `npm install` or simple find the `package.json` in the solution explore, **right-click > restore packages** and wait until it is done, there is an progress indicator in the bottom left corner.

![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/restore_packages.PNG)

----------------------------------------------------------------------------------------------------------------------

## Testing

Now that the installation is done, we can proceed to the next step *testing* and actually make a test.
The JavaScript files should always be places in the `Scripts` folder.

![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/folders.PNG)

```C#
// BowlingGame.js
(function (window) {
    function roll(pins) {
        return 0;
    };

    function score() {
        return 0;
    };

    window.roll = roll;
    window.score = score;
})(window);
```
And the test methods goes into the Specs folder.  
Remember that a test class always need a reference to the `jasmine.js` file and a reference to the class or script you wan't to test.
```C#
/// <reference path='../Scripts/jasmine/jasmine.js' />
/// <reference path='../Scripts/BowlingGame.js' />

describe('The bowling game', function () {
    it('correctly calulates the gutter game', function () {
        // Arrange
        for (i = 0; i < 20; i++) {
            roll(1);
        }

        var expected = 0;

        //Act
        var result = score();

        //Assert
        expect(result).toBe(expected);
    });

    it('does not correctly calulates the gutter game', function () {
        // Arrange
        for (i = 0; i < 20; i++) {
            roll(1);
        }

        var expected = 1;

        //Act
        var result = score();

        //Assert
        expect(result).isNot(expected);

    });
});
```

If you wish to see more examples please click [here](https://jasmine.github.io/pages/docs_home.html)
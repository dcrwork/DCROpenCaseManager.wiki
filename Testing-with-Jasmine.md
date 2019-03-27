## Installation

In order to get the test suite up and running you need to have [NodeJS](https://nodejs.org/en/) installed on your computer, if this isn't the case then go ahead and click on the link. Else feel free to proceed with this how-to.  

The next thing you wan't to do is to open **visual studio**, open the extension manager, **Tools > Extensions and Updates**, 
and install the following packages
- Chutzpah test runner context menu extension
- Chutzpah test adapter for the Test Explore
- Jasmine Snippet Pack

![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/extensions.PNG)

If you wan't to run the test through Karma you will need to follow the section below, otherwise please proceed to **Testing**
The last thing you need to do in order to get the test suite working is to restore the `npm` packages, it can be done in two ways:
1. through the terminal with `<path_to_the_roject>\OpenCasemanger` and then run the command `npm install`.
2. find the `package.json` in the solution explore, **right-click > restore packages** and wait until it is done, there is an progress indicator in the bottom left corner

The second way of installing the packages might need the visual studio workload ``Node.js development` from **Tools > Get tools and features..**

![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/restore_packages.PNG)

----------------------------------------------------------------------------------------------------------------------

## Testing
![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/folders.PNG)

Now that the installation is done, we can proceed to the next step *testing* and actually make a test.
The JavaScript files should always be placed in the `Scripts` folder.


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

Every time something is written to the test file will the test explore be updated and you should able to see the newly added test in the test explore, if the test explore isn't visible the click on the search field top right corner and search for the **test explore**.
![](https://github.com/DCRGraphsNet/DCROpenCaseManager/blob/Sprint3/ActivitiesStyle/Img/folders.PNG)


If you wish to see more examples please click [here](https://jasmine.github.io/pages/docs_home.html)
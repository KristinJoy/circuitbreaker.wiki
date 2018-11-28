# **Best Practices for Circuit Breaker**

### PicRace is going to function mainly as a Mobile-First app.  It will be necessary to keep that in mind as new design elements and functionalities are created.  

**Variable Naming Conventions:**

* In javascript all variables will be declared using camel case.

          let newVar = "This is the way we do it."

* Database names will be camelCase, as MongoDB runs on JavaScript.

* Global variables and environment variables will be entirely 'CAPITALIZED'

* Database commands will be entirely `CAPITALIZED`, separated by underscores.

* HTML classes and ids will be handled with `dash-case`.

* React components and classes will be handled with the `CapitalizationOfEachWord`.

* Transitions between variable names will be handled with `underscore_case` (ex. the-date_11-08-18).

**Code Readability Conventions**

* The braces of functions will start on the line of the function definition.

           function newFunction() {

            }

* Inline comments will be handled with a double forward slash.  Comments are also to be used to create clear divisions between major components.

          //Main Component

* Indention spacing will be handled with tab.

* Lines of code should not exceed the 80 column line length standard on Atom. 

* Each screen state will end in underscore screen. `ie. GameRoom_Screen`
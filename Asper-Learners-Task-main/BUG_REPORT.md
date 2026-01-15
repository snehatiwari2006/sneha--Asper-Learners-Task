This file explains the bugs found in the project and how i fixed them.

problem(bug1)-
The console showed an error saying some elements were null and the script was not running.

reason  & correction-
In the javascript file was loading before the HTML elements in the DOM.
I moved the<script scr="index.js"></script> tag to bottom of the bottom of the body so elements load before javascript runs.

bug2-
 the register now button appeared on the page but could not be clicked.

 reason & correction-
 In the CSS , the button had z-index:-1, which placed it behind other elements and blocked interaction.
I commented out z-index:-1 so the button stays on top and can be clicked.

bug3-
the spots counter was not behaving correctly when a user registered.

reason and correction-
The value was treated as a string and also updated incorrectly.
I corrected the javascript logic so the value is handled as a number and decreases properly after each registration.

bug4-
clicking the "confirm & submit " button did not do any action.
The submit button had type = button instead of type="submit", so the form submit event never fired.
I  changed the button type to type = "submit" so the form's submit works properly.

result-
no errors appear in the browser console.
the register botton is clickable.
the form submitss.
the spot counter update correctly.

page is now fully workable.
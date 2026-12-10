## What changed

<!-- A short description of the change. Point the reviewer at anything non-obvious. 

Added document.activeElement and element.focus() to component/dialog.jsx

 -->

## Why

<!-- The problem this solves. Link the ticket if there is one.

To return focus to the previously selected element before the modal opened. Letting a user pick up from the current Edit Plan button instead of having to tab from the top of the page. Used document.activeElement to save the current element focused before modal open. Used element.focus() upon modal close to put focus back on the previous element.

 -->

## How I tested

<!-- What you checked by hand: screens, accounts, console output, measurements. Include before and after numbers where they apply.

Before making changes I tested 5 ways of closing the modal(escape,X button, cancel button, save changes button, clicking outside the modal). All methods pushed the focus to the top of the page upon closing(except for clicking outside the modal, this highlighted the closest button to where you clicked.).
After making changes I tested with the same 5 ways. All 5 ways returned focus to the previously selected button upon modal close. 
 -->

## Screenshots

<!-- Before and after for anything visual. Console or DevTools screenshots for anything measurable. -->

## Resources
* [Screen Magnification and the Web (VIDEO)](https://www.youtube.com/watch?v=4ZRVDgeMpXc)
* [How to Make Your Website Accessible to People Who Use a Screen Magnifier](https://dev.to/_bigblind/how-to-make-your-website-accessible-to-people-who-use-a-screen-magnifier)
* [How to make your site accessible for screen magnifiers](https://axesslab.com/make-site-accessible-screen-magnifiers/)

## Specific advice

This is advice is a combination theory , anecdote and testing experience, and is not intended to be a substitute for good user research. 

We don't currently have evidence of typical magnification levels, but it is reasonable to assume that users will often have the software because they need to go to levels beyond the range of browser zoom, or magnification built into the operating system. Starting at around two times magnification gives a tester the feel of needing to scroll around page to find everything they need, but higher levels eg five times are more useful for identifying design accessibility issues. There are users who have very high levels of magnification eg 20 to 30 times which usually results in only a small number of characters being visible on the page at a time (possibly less than most word lengths). Orientation on the page becomes very difficult at high levels of magnification.

Potential issues include:
* excessive use of white (or blank) space in layouts - white space is recognised as very helpful in alllowing users to perceive and understand content on a page, particularly for needs relating to dyslexia or attention deficit disorders. However a screen magnifier user has to navigate across white space between elements of the page, whether those are individual letters, words, or blocks of content. At reasonably high levels of magnification, gaps between elements will often be larger than the visible viewport so it can be easy to lose the connection between things (more specific examples below)
* form elements with left-aligned labels - on a form with multiple fields where the label text is left-aligned, unless the labels are very similar in length then the shortest label text results in the largest gap between the end of the label and the beginning of the form field. Unless there are other visual clues such as horizontal lines/borders or different background colours, then it can be very difficult to keep track of the label in relation to the form field
* tables using the full width of the page - to make tables look neat within the page it is usual to expand table content to the full width. This can have the result of leaving large areas of blank space between columns of data. 
Unless there are other visual clues such as cell borders or different background colours, then it can be very difficult to keep track of the relationships between cells and their neighbours, and in particular relationships between cells and their relevant row or column headers

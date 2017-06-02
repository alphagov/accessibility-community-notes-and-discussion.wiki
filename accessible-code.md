# Notes for people writing frontend code

This is a work in progress!

## Different types of developer
* Front end developer - works predominantly on the user interface
* Full stack developer - works on both the front end and back
* Backend developer - predominantly works on the back end

In government, many delivery teams do not have dedicated front-end developers. Often teams rely on 'full stack developers' who may place less importance on the interface and user experience. Furthermore, backend developers can often be responsible for implementing front end code.

Accessibility knowledge and experience is commonly low in developers.

## What a developer building a web interface should know
* A developer's responsibility with regard to accessibility
* To different modes of interaction (input/output - assistive tech)
* The Web Content Accessibility Guidelines
* It's easy to accidentally introduce barriers in your HTML, CSS, JS and WAI-ARIA
* Following some basic principles will make you life easier - progressive enhancement, semantic HTML, the [rules of WAI-ARIA](https://www.w3.org/TR/using-aria/)
* An understanding of the Accessibility API and accessible names etc
* Common barriers/issues/gotchas
* There are lots of free tools to help you test - including free assistive tech
* How to test and what to look out for
* Where to go for help - to learn, to implement, to test, to fix
### Other stuff that could be useful
* [How to to enable full keyboard access on a Mac](http://www.cultofmac.com/230346/enable-and-use-full-keyboard-access-on-your-mac-os-x-tips/)
* How to use PC assistive technology on a MAC (JAWS, NVDA) if using a MAC
* How to get tools and set them up

## The responsibility of a developer
* Identify accessibility issues in content and design and ask the person responsible for them to provide accessible versions before implementing in code
* Build with accessibility in mind when implementing an interface - this includes complying with WCAG, following usability best practice and ensuring compatible with different modes of interaction and assistive technologies
* Check the accessibility of an implementation, using a number of techniques (automated accessibility tool and manual checks) and fix any issues identified
* Help come up with solutions and fixes to issues identified by an audit or usability testing

## Modes of interaction
### input mechanisms
* Use a keyboard
* Use touch
* Use speech recognition - dragon, windows speech recognition, dictation
  * also Speech assistance -  Siri, Google Talk, Cortana 
  * and Voice interfaces - Alexa and Google Home
* Alternate input devices - sip and puff, eye gaze tracking, switch device (on screen keyboard)
### Output mechanisms
* Increase font size
* Change colours
* Use screen magnification
* Use Text to audio - screen reader, literacy software
* Use Text to touch - electronic braille

## How to build with accessibility in mind
1. Add content in a logical order
2. Pick most appropriate markup (HTML, aria landmark roles and and aria attributes not dependent on JS)
3. Add CSS - ensure no barriers introduced
4. Add JS - ensure no barriers introduced
5. Add WAI-ARIA required with JS interaction (add with JS)
6. Check for accessibility issues

## Common content barriers
### Caused by developer
* Content added to source file in a non-logical order
### Reliant on content creators
* Appropriate alternative text for images not provided
* Captions not provided
* Transcript not provided
* Summary information not provided for complex tables - caption, in page explanation
* Form missing informative error messages

## Common design barriers
Barriers which are the responsibility of the designer rather than the developer
* Elements to close together
* Forms without submit buttons
* Interactions without adequate physical controls - eg maps
* Poor colour contrast
* Poor typography - small font size, long line length, extreme line height
* Links that are not distinctive
* Poor usage of headings
* Text in image rather than HTML
* Inappropriate link text - eg click here

## Common HTML barriers
* Language not set for page
* Page title not unique
* Headings not implemented correctly - bad markup and/or not hierarchical
* Links/buttons using incorrect markup
* incorrect use of tabindex
* Table headings and data not associated
* Forms labels not associated with inputs - for and id
* Placeholder used instead of label
* Sets of radio buttons or checkboxes not using fieldset and legend
* Sets of radio buttons and checkboxes not having unique labels
* Required fields not indicated in markup - (which is better accessibility supported?)
* Form hints not associated with inputs
* Form errors not associated with fields
* Missing alt attribute
* Alternative text duplicates text already on page
* links wrapped around too many elements / content - eg link text and summary
* title attribute used (only okay to use to give accessible name to a firm field)
* duplicate links - eg image and text
* Aural clutter caused by tool much structural HTML (eg links inside heading inside list and forms inside lists)
* Landmarks not used
* Appropriate titles not provided for multiple nav element
* missing roles from landmarks (required to support IE). Ignore W3C conformance checker warning
* skip link not working as no tabindex=-1 provided (need to check)
* main element wrapped around navigation elements

## Common CSS barriers
* Foreground and background colour not set
* Forms inputs not having a border
* Colour contrast not sufficient
* Visible focus removed
* Using display none to hide content that needs to be available to screen readers (e.g form label)
* links and buttons missing accessible name - only communicated visually
* Setting height using pixels on containers which won't resize
* Generating core content using CSS
* Using !important in CSS to set font size, foreground and background colour

Take care of changing order of content using css - could result in issues for keyboard users and order of visual focus

@todo: Investigate - does display:table result in screen readers treating that content as tables

## Common JS barriers
* Screen updates not announced - progress, loading
* Focus not moved to new content - eg modal dialog and ajax content
* Focus not constrained to dialogs
* Form submits without button being selected
* Video/audio auto playing
* Content updating automatically
* No way to stop moving content - eg carousel
* Revealed content appears after button
* link looks like button but button behaviour (space bar) not implemented
* javascript keyboard short cuts don't work with windows screen readers - therefore musn't be the only way to do it (eg load more tweets)

## Common WAI-ARIA barriers
* invalid aria attribute or value used (can be found with https://validator.w3.org/nu/)
* mode=application used 
* wai-aria used instead of native HTML or attribute
* native semantics changed using WAI-ARIA (eg heading changed into a button)
* interactive ARIA controls not usable with the keyboard
* role="presentation" or aria-hidden="true" used on a visible focusable element
* interactive element does not have an accessible name.
* link with role=button does not have keyboard functionality added
* expected keyboard interactions not implemented for an interactive component (e.g tabs) - see https://www.w3.org/TR/wai-aria-practices-1.1/
* aria attributes that support javascript functionality are in original markup rather than added with js (eg sortable table)
* aria live announcements not usable - too much content announced or too frequent (eg search results)
* aria live announcements not usable - tiny amount of information too infrequently announced (eg text field limit counter)
* accessible name override with something that is completely different (as this won't work for speech recognition)

## Common Backend barriers
* Captcha used 
* Time limit set for submitting a form with no way to override or extend

## Ideas for developer modules/workshops
* Using progressive enhancement to get lots of accessibility for free
* Understanding accessibility mechanics - accessibility tree, Accessible name, role and state, keyboard interaction
* Keyboard interaction
* Focus management
* Intro to WAI-ARIA
* WAI-ARIA misuse
* Picking an automated accessibility testing tools
* How to test for accessibility
* How to use a screen reader
* How to use a speech recognition software (Dragon)
* How to use screen magnification software (ZoomText)
* How to verify if you have an AT support issues (isolate problem in a test case, test it with a combination of AT and browsers, ask the community to discuss/validate).
* How to report issues - browsers and ATs

## Best practice notes
* Start with content in the correct order, then add the most appropriate HTML elements, then style with CSS and then enhance with JavaScript, add WAI-ARIA if needed (Progressive enhancement)
* Images have alternative text (so if you can't see the image you can still read the text).
* Headings are correctly used (they're not just ordinary text made to look big and bold).
* Headings correctly convey section structure.
* Tables are used for laying out tabular information and have proper headings and summaries.
* Groups of related items are marked up as lists (ordered or unordered as appropriate). 
* Forms use correct markup so labels, hints and errors are associated with correct fields.
* Most appropriate HTML elements are used for content and interactive elements
* HTML sectioning elements are used to structure landmark chunks of the page.
* Visual presentation is defined in 'stylesheets' and is not embedded in the pages.
* Information that is communicated visually is also provided in code (so can be announced by screen readers)
* Everything works with a keyboard, with no keyboard traps
* Everything works with touch.
* Text re-sizes according to user preference. 
* WAI-ARIA is only added when it is needed
* If WAI-ARIA is used it is used correctly
* Run an automated tool such as aXe to identify common accessibility issues early and easily
* Perform manual checks to identify issues that a tool can't pick up
* Do some basic testing in JAWS and IE, NVDA and firefox and VoiceOver and Safari.
* Do some testing in Dragon
* Do some testing in ZoomText

## How to check for accessibility issues
1. Run an automated tool - aXe, Tenon - as part of build if possible. Feed back any issues to manufacturer.
2. Run HTML validator
3. Test with keyboard
4. Check colour contrast
5. Change colour - override CSS (firefox)
6. Change colour - windows 10 + edge
7. Check with no colour
8. Test for zoom
9. Test for text resize in the browser - http://www.bbc.co.uk/guidelines/futuremedia/accessibility/html/resize-zoom.shtml https://alastairc.ac/2013/08/browser-zoom-great-for-accessibility/
10. Turn of CSS / run in Lynx
11. Inspect accessible name, role and state - chrome
12. Check WCAG compliance using a manual checklist (18F / NZGOV)
13. Check in screen readers
14. Check with voice recognition
15. Check with screen magnification

## WCAG success criteria related to code and developers
### Level A
#### [1.1.1 Non-text content](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html)
All non-text content like images, charts, icons and infographics, must have an appropriate text equivalent. This ensures that information conveyed by non-text content is available to people who cannot see it, like screen reader users.
##### Requirements
* Images (like logos) that communicate information have short text descriptions;
* Images (like infographics) that communicate complex information also have longer text descriptions within the same page;
* Decorative images have empty text descriptions.
##### Common issues
* The image communicates information but does not have a text description;
* The text description does not communicate the same information as the image;
* The image uses colour to convey information, but the text description does not include the information conveyed by colour in the image;
* The image has a text description but, like a placeholder or file name, it does not communicate the information in the image;
* The image has a text description that is an exact duplication of content elsewhere on the page.
##### Useful resources
* [W3C Requirements for providing text to act as an alternative for images](https://www.w3.org/TR/html51/semantics-embedded-content.html#alt-text)
* [W3C Alt text decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/)
#### [1.2.1 Audio-only and video-only](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-av-only-alt.html)
All content that is audio-only like a podcast, or video-only like a silent movie, must have an appropriate alternative. This ensures that information communicated for sight and sound is available to people who cannot see or hear.
##### Requirements
* Audio only content that communicates information (like a podcast) has a text transcript;
* Video-only content that communicates information (like a silent movie) has a text transcript or is described in audio.
##### Common issues
* Audio-only content that communicates information does not have a text transcript;
* Video-only content that communicates information does not have a text transcript or an audio description;
* The text transcript for audio-only or video-only content is not clearly labelled as such.
* The text transcript for audio-only or video-only content is not on the same page, or is not available from a link before the media player in the source order.
##### Useful resources
* [What are transcripts?](https://www.nomensa.com/blog/2010/what-are-transcripts/)
#### [1.2.2 Captions](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-captions.html)
Video content like instructional videos, promotions and interviews, must have captions that are synchronised with the audio content of the video. This ensures that the information communicated by the audio part of the video is available to people who cannot hear it.
##### Requirements
* All video content has captions that are synchronised with the audio content of the video.
##### Common issues
* The video does not have synchronised captions;
* The video has captions but they are not synchronised with the audio content of the video.
##### Useful resources
* [What are captions?](https://www.nomensa.com/blog/2010/what-are-captions)
* [Sounding out the web: accessibility for Deaf and hard of hearing people (Part 2](https://www.paciellogroup.com/blog/2017/03/sounding-out-the-web-accessibility-for-deaf-and-hard-of-hearing-people-part-2/)
#### [1.2.3 Audio description or media alternative](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc.html)
Video content like instructional videos must have audio description, unless it already has a text alternative. This ensures that information communicated visually in the video is available to people who cannot see it.
##### Requirements
* Video content is audio described, or has a text alternative that describes the visual content of the video.
##### Common issues
* The video does not have audio description or a text alternative;
* The audio description is not synchronised to complement the audio content of the video;
* The text transcript or audio described version of the video is not clearly labelled as such.
* The text transcript for the video is not on the same page, or is not available from a link before the media player in the source order.
##### Useful resources
* [What is audio description?](https://www.nomensa.com/blog/2010/what-is-audio-description)
#### [1.3.1 Info and relationships](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html)
When content structures like tables, lists and headings are communicated visually, they must also be communicated in ways that assistive technologies can understand. This ensures that content structures are available to screen reader, screen magnifier and speech recognition tool users.
##### Requirements
* Tabular data is presented using proper HTML markup (```<table>```, ```<tr>```, ```<th>```, and ```<td>``` elements);
* Lists of items are presented using proper HTML markup (```<ul>```, ```<ol>```, and ```<li>``` elements);
* Headings are presented using proper HTML markup (```<h1>``` through ```<h6>``` elements);
* Form fields have properly associated ```<label>``` elements;
* Sets of radio buttons or checkboxes have a ```<fieldset>``` element to group them together, and a ```<legend>``` element to provide a label for the group; 
* Form fields with format requirements or other additional information have properly associated hints.
##### Common issues
* Tabular data is displayed using CSS to present the appearance of a table, but the proper HTML markup has not been used;
* A list of items is presented using line breaks to separate each item, and the proper HTML markup has not been used;
* Headings are text styled with CSS, and the proper HTML markup has not been used;
* Headings use the proper HTML markup, but do not accurately represent the hierarchy of content on the page (starting with ```<h1>```, then ```<h2>``` for each section, ```<h3>``` for each sub-section and so on);
* Form fields do not have labels;
* Form fields have labels but they are not properly associated with their corresponding fields;
* Sets of radio buttons or checkboxes are not grouped inside a ```<fieldset>``` element, and do not have a ```<legend>``` element to provide a label for the group;
* Form fields have format requirements or additional information, but it is not properly associated with the corresponding field.
##### Useful resources
* [Using HTML headings](https://www.nomensa.com/blog/2010/using-html-headings)
* [Using HTML lists](https://www.nomensa.com/blog/2011/using-html-lists)
* [Tables, more than just rows and columns](https://www.nomensa.com/blog/2008/tables-more-than-just-rows-and-cells)
#### [1.3.2 Meaningful sequence](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-sequence.html)
When the order of content is important, the content order must be preserved no matter how it is presented to the user. This ensures that the order of content is meaningful whether someone is looking at it, listening to it with a screen reader, or has stripped out visual styling using a browser plugin.
##### Requirements
* The visual order of content matches the underlying code order;
* Tabular data is presented using proper HTML markup (```<table>```, ```<tr>```, ```<th>```, and ```<td>``` elements).
##### Common issues
* The DOM order does not match the visual order because CSS properties like flexbox and grid-layout have been used to alter the visual presentation;
* When CSS styles are disabled, the content order is meaningless;
* Tabular data is displayed using CSS to present the appearance of a table, but the proper HTML markup has not been used;
* The tabindex attribute has been used to force a tab order through the content.
##### Useful resources
* [FlexBox and the keyboard navigation disconnect](http://tink.uk/flexbox-the-keyboard-navigation-disconnect/)
* [Using the tabindex attribute](https://www.paciellogroup.com/blog/2014/08/using-the-tabindex-attribute/)
#### [1.3.3 Sensory characteristics](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html)
Instructions must not depend on sensory characteristics like shape, size, colour, or location. This ensures that instructions can be understood by users who are unable to see or recognise information communicated using sensory characteristics.
##### Requirements
* Do not use shape, size, colour, or location to communicate instructions.
##### Common issues
* An instruction tells users to "activate the green button";
* An instruction tells users to "use the menu on the left of the page";
* An instruction tells users they can "find more information in the square box";
* An instruction tells users to "follow the biggest link in the tag cloud".
##### Useful resources
* TBC
#### [1.4.2 Audio control](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html)
When audio or video plays automatically on a page, it should last for less than three seconds or there must be a way to pause/stop it. This ensures that people who listen to content with a screen reader can do so without it being drowned out by the audio/video.
##### Requirements
* Audio or video content that plays automatically lasts for three seconds or less;
* Audio or video that plays automatically and lasts for more than three seconds, can be paused and/or stopped.
##### Common issues
* Audio or video plays automatically for more than three seconds, but cannot be paused or stopped by the user.
##### Useful resources
* TBC
#### [2.2.1 Keyboard](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html)
It must be possible for someone using a keyboard or touch device to complete all tasks in a service. This ensures that people with mobility impairments who do not use a mouse can successfully complete their goals.
##### Requirements
* All interaction and functionality is usable with a keyboard;
* All interaction and functionality is usable on a touch-screen device.
##### Common issues
* A custom widget has been created, but the necessary keyboard support has not been provided;
* An ```<a>``` element has been used as the basis for a button, but the additional keyboard interaction (activation with the space key) has not been provided;
* A dialogue opens but cannot be dismissed by touch, because it does not have a close button;
* The tabindex attribute has been used with a value of "-1" to mistakenly remove it from the tab order.
##### Useful resources
* [Keyboard accessibility](http://webaim.org/techniques/keyboard/)
* [Using the tabindex attribute](https://www.paciellogroup.com/blog/2014/08/using-the-tabindex-attribute/)
* [Ridiculously easy trick for keyboard accessibility](http://www.karlgroves.com/2014/11/24/ridiculously-easy-trick-for-keyboard-accessibility/)
#### [2.2.2 No keyboard trap](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-trapping.html)
When someone using a keyboard to navigate content moves to an element, they must be able to move away from it again. This ensures that people who use a keyboard do not get stuck on any part of the page.
##### Requirements
* Keyboard focus can move to an element and away again.
##### Common issues
* A dialogue opens but cannot be closed with the keyboard, preventing the user from accessing the original content underneath;
* Content is presented in an infinite scroll, so a keyboard user is forced to tab through everything before they can exit the scroll area.
##### Useful resources
* TBC
#### [2.2.1 Timing adjustable](https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-required-behaviors.html)
When a time limit like a session timeout is set, it must be possible for the user to turn it off, delay it, or extend the length of time. This ensures that people who need longer to complete tasks because of cognitive or mobility impairments, are able to do so comfortably.
##### Requirements
* A mechanism is available to let users turn off, delay or extend time limits.
##### Common issues
* A time limit is set, but a user is unable to turn it off, delay it, or extend it;
* A time limit warning is displayed, but a user's attention is not drawn to it in an appropriate way.
##### Useful resources
* [Accessible timeout notifications](https://www.google.co.uk/search?client=firefox-b-ab&q=tink.uk+%2B+alerts&oq=tink.uk+%2B+alerts&gs_l=serp.3...11843.19075.0.19198.33.31.2.0.0.0.222.2583.24j5j1.30.0....0...1.1.64.serp..1.28.2205.0..0j0i131k1j0i67k1j0i10i67k1j0i10k1j0i13k1j0i13i10k1j0i30k1j0i8i30k1j0i8i10i30k1j0i22i30k1j0i22i10i30k1j0i13i30k1j0i13i5i30k1j0i8i13i30k1j0i8i13i10i30k1j33i160k1j33i21k1.qfLU1yJF7Ig)
#### [2.2.2 Pause, stop, hide](https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-pause.html)
When content moves (is animated, blinks or scrolls) automatically for more than five seconds, or when content automatically updates on the page, it must be possible for users to Pause, stop or hide it. This ensures that people with cognitive disabilities that affect focus and concentration, are not distracted by movement.
##### Requirements
* A mechanism is available that lets users pause, stop or hide the moving or updating content;
* Content does not move (animate, blink or scroll) for more than five seconds;
* Content does not update automatically.
##### Common issues
* Content moves for more than five seconds but there is no mechanism for a user to pause, stop or hide it.
##### Useful resources
* TBC
#### [2.3.1 Three flashes or below](https://www.w3.org/TR/UNDERSTANDING-WCAG20/seizure-does-not-violate.html)
A page must not contain content that flashes more than three times a second. This ensures that people with conditions like photosensitive Epilepsy are protected from harmful seizures.
##### Requirements
* Content does not flash more than three times a second.
##### Common issues
* Content flashes at more than three times a second.
##### Useful resources
* TBC
#### [2.4.1 Bypass blocks](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html)
When there is repeated content (like a header) at the top of the page, there must be a way for keyboard users to move focus directly to the start of the main content area of the page. This ensures that people who do not use a mouse can quickly and easily reach the primary content of the page.
##### Requirements
* A "Skip to main content" link is provided, and the link is located close to the start of the page;
* The ```<main>``` element is used to represent the main content area of the page.
##### Common issues
* The ```<main>``` element has been used, but there is no skip link that points to it;
* A skip link has been provided, but it does not work in all supported browsers;
* A skip link is provided, but it is only available to screen reader users.
##### Useful resources
* TBC
#### [2.4.2 Page title](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-title.html)
Each page must have a unique title that indicates its topic or purpose. This ensures that people with cognitive disabilities can quickly orientate themselves within the service and identify the purpose of the page without interpreting its entire contents.
##### Requirements
* Each page has a title that is unique within the service;
* Each page has a title that indicates its topic or purpose.
##### Common issues
* The page title is not unique within the service;
* The page title does not indicate its topic or purpose;
* The title does not indicate the page is part of a service on Gov.UK;
* The page title does not change because the service is a Single Page Application (SPA).
##### Useful resources
* [How to write better page titles](https://www.nomensa.com/blog/2013/how-to-write-better-page-titles)
#### [2.4.3 Focus order](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-order.html)
It must be possible to navigate through content in a way that makes sense. This ensures that content can be navigated in a logical way by screen reader users, keyboard users, and people who choose to use their own CSS style sheets.
##### Requirements
* The visible focus order matches the DOM focus order.
##### Common issues
* The DOM order does not match the visual order because CSS properties like flexbox and grid-layout have been used to alter the visual presentation;
* When CSS styles are disabled, the focus order is meaningless;
* When a user interaction causes content to be displayed, it does so before the trigger control in the DOM order.
##### Useful resources
* TBC
#### [2.4.4 Link purpose (in context)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-refs.html)
The purpose of every link must be clear from its link text, or its link text plus associated content if assistive technologies recognise the association. This ensures that screen reader users can understand the purpose of links without reading nearby content, and that speech recognition users can target links accurately using voice commands.
##### Requirements
* Link text clearly indicates the purpose of the link;
* Multiple links that point to the same destination have the same link text;
* Links have accessible names.
##### Common issues
* A link has text that does not indicate its purpose;
* A link points to the same destination as another link, but uses different link text;
* A link points to a unique destination, but uses the same text as other links;
* A link has text that depends on nearby content to be understood, but that content is not automatically identified by assistive technologies;
* A link uses a CSS background image, and has no visible accessible name.
##### Useful resources
* [Notes on accessible CSS image sprites](https://www.paciellogroup.com/blog/2012/08/notes-on-accessible-css-image-sprites/)
* [What is an accessible name?](https://www.paciellogroup.com/blog/2017/04/what-is-an-accessible-name/)
#### [3.3.1 Error identification](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-identified.html)
When an error occurs the user is informed what caused the error, and the error is described in text. This ensures that the error is available to people who cannot see, distinguish colours, or understand icons and other visual cues.
##### Requirements
* Each error is described in text;
* Each error is associated with the field it relates to;
* Multiple errors are summarised at the top of the form.
##### Common issues
* An error is only indicated by a red border around the field;
* An error is only indicated by an icon near to the field;
* An error is described in text, but it is not associated with the field it relates to;
* Multiple errors occur, but no summary is provided;
* An error summary is provided, but keyboard focus is not taken to it.
##### Useful resources
* TBC
#### [3.3.2 Labels or instructions](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html)
When data must be entered in a specific format or in a particular way, clear instructions must be associated with the form field. This ensures that everyone understands any requirements for entering data, and does so in a way that ensures that people unable to see the information are made aware of it by their screen readers.
##### Requirements
* Instructions are provided for fields that require data to be entered in a specific format;
* Instructions are properly associated with the relevant form field.
##### Common issues
* Data is expected in a specific format, but no iinstructions have been provided;
* Instructions have been provided, but they are not associated with the relevant field.
##### Useful resources
* [Using aria-describedby to provide form hints](https://www.paciellogroup.com/blog/2014/12/using-aria-describedby-to-provide-helpful-form-hints/)
* [Basic form hints](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/forms/Basic_form_hints)
#### [4.1.1 Parsing](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html)
The code of the page must not cause browser or assistive technology conflicts. This ensures that content and functionality is presented in a way that works reliably across all supported browsers and assistive technologies.
##### Requirements
* HTML code must conform to the standard identified in the doctype statement;
* ARIA code must conform to the rules for use with the host language (HTML).
##### Common issues
* HTML elements are not well formed (opened and closed properly);
* HTML elements include invalid attributes;
* HTML id attributes use duplicate values within the same page;
* ARIA attributes are invalid.
##### Useful resources
* [W3C conformance validator](https://validator.w3.org/nu/)
#### [4.41.2 Name, role, value](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-rsv.html)
All interactive components must have an accessible name and role, and the state of the component must be communicated to assistive technologies. This ensures that screen reader users understand the purpose (role) of every component, how to identify it (name), and what state it is in.
##### Requirements
* All interactive elements and components have an accessible name;
* All interactive elements and components have a role (either implicit or explicit);
* All interactive elements and components communicate information about their state.
##### Common issues
* An ```<a>``` or ```<button>``` element contains no text content, and so has no accessible name;
* A form field has no associated ```<label>``` element, and so has no accessible name;
* A set of tabs is created using ```<ul>```, ```<li>```, and ```<a>``` elements, but ARIA has not been used to provide the `tablist`, `tab`, and `tabpanel` roles;
* An ```<a>``` element has been used as the basis for a button, but the ARIA `button` role has not been applied;
* A button is used as the trigger to disclose content, but the `aria-expanded` attribute has not been used to communicate the disclosure component's current state;
* A ```<div>``` or ```<span>``` has been used as the basis for an interactive component, but ARIA has not been used to identify the purpose of the component (or its constituent parts).
##### Useful resources
* [What is an accessible name?](https://www.paciellogroup.com/blog/2017/04/what-is-an-accessible-name/)
* [WCAG 2.0 parsing criterion is a PITA](https://www.paciellogroup.com/blog/2015/11/wcag-2-0-parsing-criterion-is-a-pita/)
* [What does accessibility supported mean?](https://www.paciellogroup.com/blog/2016/08/what-does-accessibility-supported-mean/)
* [Understanding semantics](http://tink.uk/understanding-semantics/)
### Level AA
#### [1.2.4Captions (live)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-real-time-captions.html)
Live broadcast video must have captions that are synchronised with the audio content of the video. This ensures that the information communicated by the audio part of the video is available to people who cannot hear it.
##### Requirements
* All live video content has captions that are synchronised with the audio content of the video.
##### Common issues
* The live video does not have synchronised captions;
* The live video has captions but they are not synchronised with the audio content of the video.
##### Useful resources
* [What are captions?](https://www.nomensa.com/blog/2010/what-are-captions)
* [Sounding out the web: accessibility for Deaf and hard of hearing people (Part 2](https://www.paciellogroup.com/blog/2017/03/sounding-out-the-web-accessibility-for-deaf-and-hard-of-hearing-people-part-2/)
#### [1.2.5 Audio description (pre-recorded)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc-only.html)
Video content like instructional videos must have audio description. This ensures that information communicated visually in the video is available to people who cannot see it.
##### Requirements
* Video that includes important visual information has audio description;
* The audio description is selectable by the user.
##### Common issues
* A video includes important visual information but does not have audio description;
* The audio description does not describe important information communicated visually in the video;
* The audio description is not synchronised to complement the audio content of the video.
##### Useful resources
* [What is audio description?](https://www.nomensa.com/blog/2010/what-is-audio-description)
#### [1.4.3 Contrast minimum](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)
Text must have a contrast ratio of at least 4.5:1 against its background colour. This makes content easier for everyone to read, but especially partially sighted people.
##### Requirements
* Text (whether plain text or in an image) has a contrast ratio of at least 4.5:1 against its background colour.
##### Common issues
* Text does not have a contrast ratio of at least 4.5:1 against its background colour.
##### Useful resources
* TBC
#### [1.4.4 Resize text](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html)
It must be possible for people to increase the size of text by up to 200%. This ensures that partially sighted people can comfortably read content.
##### Requirements
* We need to decide whether we want to use text resize or zoom as the preferred mechanism.
#### [1.4.5 Images of text](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-text-presentation.html)
Text must not be presented as part of an image because it cannot be resized, and it deteriorates in quality when magnified. This means that everyone is able to read and access information presented in text.
##### Requirements
* Text is not presented as part of an image;
* Text is presented using plain text and styled with CSS.
##### Common issues
* Images contain text.
##### Useful resources
* TBC.
#### [2.4.5 Multiple ways](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-mult-loc.html)
Unless the service is a series of steps, there must be different ways for people to locate and navigate content. Different people will have different preferences, for example someone with a cognitive disability may prefer to browse a sitemap to locate content, whereas someone using magnification may prefer to use search instead of scroll through a lengthy navigation block.
##### Requirements
* Hmm. Difficult to phrase this in a way that's relevant for GDS.
#### [2.4.6 Headings and labels](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html)
Headings must indicate the topic or purpose of the content in that section of the page, and labels must indicate the purpose of the field they relate to. This ensures people with reading difficulties can understand the purpose of content, and that screen reader users can easily navigate to relevant sections of content on the page.
##### Requirements
* Headings describe the purpose or topic of the content that follows;
* Labels indicate the purpose of the fields they relate to.
##### Common issues
* A heading does not indicate the purpose or topic of the content that follows;
* A label does not indicate the purpose of the field it relates to.
##### Useful resources
* TBC
#### [2.4.7 Focus visible](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-visible.html)
It must be easy to tell which element has keyboard focus. This helps sighted keyboard users orient themselves within the page, and confidently interact with it.
##### Requirements
* Interactive elements like links, buttons, and form fields, have a visible focus indicator.
##### Common issues
* The browser default focus indicator has not been replaced with something that is easier to see;
* An indicator has been provided for mouse hover, but not duplicated for keyboard focus.
##### Useful resources
* TBC.

#### [3.1.1 Language of page](http://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-doc-lang-id.html)
The written language of the page must be identified in the code of the web page. This makes sure that screen readers automatically use the correct speech libraries for accent and pronunciation.
##### Requirements
* The language is identified using the `lang` attribute of the ```<html``` element.
##### Common issues
* No `lang` attribute is present on the ```<html>``` element.
* The `lang` attribute is present on the ```<html>``` element, but it incorrectly identifies the language of the page.
##### Useful resources
* [Working with Language on the Web - W3C i18n tutorial](https://www.w3.org/International/tutorials/language-decl/)
[Language on the Web](https://www.w3.org/International/getting-started/language)

#### [3.1.2 Language of parts](https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-other-lang-id.html)
When content is displayed in a language that is different from the primary language of the page, it must be indicated in a way that assistive technologies understand. This ensures that screen readers switch to the appropriate accent and pronunciation for that language.
##### Requirements
* Content that is written in a different language from the primary language of the page, is identified using HTML (the lang attribute).
##### Common issues
* Content uses a different language, but the change in language is not identified in the HTML;
* Content uses a different language, and the wrong language is identified in the HTML.
##### Useful resources
* [Using the HTML lang attribute](https://www.paciellogroup.com/blog/2016/06/using-the-html-lang-attribute/)
#### [3.2.3 Consistent navigation](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-locations.html)
When ways to navigate content are repeated on multiple pages, they must be presented in a consistent manner. This makes it easier for people to learn how to navigate the service, and it enables people to develop strategies (like using screen reader shortcuts) for more efficient navigation.
##### Requirements
* Navigation mechanisms are presented consistently wherever they are used.
##### Common issues
* A main navigation block is used on multiple pages, but is located in a different place on each page;
* A breadcrumb navigation is used on multiple pages, but is presented in a different format on each page.
##### Useful resources
* TBC.
#### [3.2.4 Consistent identification](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-functionality.html)
When features with the same functionality are used in multiple places, they must be identified in a consistent way. This helps screen reader users correctly identify the type and purpose of the functionality.
##### Requirements
* An icon has the same alternative text wherever it is used;
* Buttons for "Next", "Previous", and "Continue", are labelled consistently wherever they are used;
* Form fields with the same purpose are consistently labelled wherever they are used.
##### Common issues
* An icon is used to denote a file download, but has a different alternate text whenever it is used;
* A search facility is provided on every page, but the text field and button have different labels on each page.
##### Useful resources
* TBC.
#### [3.3.3 Error suggestion](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-suggestions.html)
When an error is detected, suggestions for correcting the issue must be provided unless the suggestion comprimises security. This helps everyone resolve issues more easily, but especially people with cognitive disabilities who find processing information difficult.
##### Requirements
* When an error is detected, a suggestion is provided to help the user correct the issue.
##### Common issues
* An error is detected and the user is notified, but no suggestion is given to help them resolve it;
A login error is detected and a suggestion is provided, but it comprimises security by revelaing that a particular username exists.
##### Useful resources
* TBC.
#### [3.3.4 Error prevention (legal, financial, data](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-reversible.html)
When completion of a form causes a legal commitment, triggers a financial transaction, or gives consent for personal data to be updated or changed, the user must be able to review, correct, and confirm that the information they have entered is correct, or they must be able to reverse the decision. This provides safeguards to help people with all disabilities, but especially those who are vulnerable to making mistakes.
##### Requirements
* When data is submitted leading to a legal commitment, financial transaction, or to update or change personal data, an interim page is presented that allows the user to review, correct, and confirm the information they have entered.
##### Common issues
* TBC.
##### Useful resources
* TBC.
## Related resources
* [New Zealand Government: ARIA AND A11Y WORKSHOP 2016](http://govtnz.github.io/web-standards/workshops/NZ-Govt-ARIA-A11y-workshop-2016/)
* [New Zealand Government: Web Standards self-assessment methodology](http://govtnz.github.io/web-standards/guidance/assessment-guides/)
* [New Zealand Government: Web Accessibility Standard 1.0 Assessment Guide](http://govtnz.github.io/web-standards/guidance/assessment-guides/web-a11y-standard-assessment-guide.html)
* [BBC: Accessibility, News and Developers](https://bbc-news.github.io/accessibility-news-and-you/accessibility-news-and-developers)
* [BBC: HTML Accessibility Standards v2.0](http://www.bbc.co.uk/guidelines/futuremedia/accessibility/html/)
* [egghead.io: Start Building Accessible Web Applications Today (VIDEO)](https://egghead.io/courses/start-building-accessible-web-applications-today)
* [WebAIR: Web Accessibility Information Resource](https://www.cs.york.ac.uk/hci/webair/index.htm)
* [WAI: Tips on Developing for Web Accessibility](https://www.w3.org/WAI/gettingstarted/tips/developing.html)
* [Writing HTML with accessibility in mind](https://medium.com/@matuzo/writing-html-with-accessibility-in-mind-a62026493412#.klmu8kg4r)
* [HTML Best Practices](http://html.cita.illinois.edu/)
* [html5accessibility.com/tests/](http://www.html5accessibility.com/tests/)
* [html5accessibility.com/tests/roles-land](http://www.html5accessibility.com/tests/roles-land.html)
* [html5accessibility.com/tests/structural-elements](http://www.html5accessibility.com/tests/structural-elements.html)
* [CSS, Accessibility, and You VIDEO](https://teamtreehouse.com/library/css-accessibility-and-you)
* [WCAG 2.0 filtered by Dev role](http://code.viget.com/interactive-wcag/#responsibility=dev&level=aaa)
* [WCAG 2.0 filtered by Frontend Dev role](http://code.viget.com/interactive-wcag/#responsibility=fed&level=aaa)
* [IBM Va11yS: Verified Accessibility Samples](https://ibma.github.io/Va11yS/)
* [ARIA Examples](http://heydonworks.com/practical_aria_examples/)
* [Accessible jQuery plugins](https://a11y.nicolas-hoffmann.net/)
* [W3C: Using ARIA](https://w3c.github.io/using-aria/)
* [W3C: ARIA in HTML](https://w3c.github.io/html-aria/)
* [The ARIA Role Matrices](http://whatsock.com/training/matrices/)
* [NDA: Developer's introduction and index](http://universaldesign.ie/Technology-ICT/Web-accessibility-techniques/Developer-s-introduction-and-index/)
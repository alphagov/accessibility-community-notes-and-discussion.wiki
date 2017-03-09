# WCAG 2.0 A and AA Fails

## 1.1 Text Alternatives
All non-text content must also be available in text.

### 1.1.1 Non-text Content

#### Example fails:

* The image is not a purely decorative image and does not have a text alternative.
* The text alternative does not convey the same information or function as the non-text content.
* An image uses colour differences to convey information, but the text alternative does not include the information conveyed by colour in the image.
* The text alternative is not an alternative, e.g. it is a filename or generic placeholder text.
* The text alternative of non-text content that serves as a CAPTCHA does not identify it as a CAPTCHA.

Also:

* Image does not have an alt attribute

## 1.2 Time-based Media
All time-based media must have an alternative provided. This includes media that is audio- or video-only, synchronised audio and video, as well as audio and/or video combined with interaction.

### 1.2.1 Audio-only and Video-only (Prerecorded) (A)
#### Example fails:

* The audio-only or video-only content does not have a descriptive text transcript.
* The descriptive text transcript gives different or inaccurate information than that provided by the audio-only or video-only content.
* The descriptive text transcript is not clearly labelled as transcript of the audio-only or video-only content.

### 1.2.2 Captions (Prerecorded) (A)
#### Example fails:

* The synchronized media content is high-stakes and has no captions.
* The synchronized media is more than 10 business days old and has no captions.
* The captions don’t provide an accurate rendition of the meaningful audio information. 

### 1.2.3 Audio Description or Media Alternative (A)
#### Example fails:

* The synchronized media content does not have a descriptive text transcript.
* The descriptive text transcript gives different information or inaccurate information.
* The descriptive transcript is not clearly labelled as being a descriptive text transcript for the synchronized media.

### 1.2.4 Captions (Live) (AA)
#### Example fails:

* The synchronized media is high-stakes and has no captions.

### 1.2.5 Audio Description (Prerecorded) (AA)
#### Example fails:

* The synchronized media content does not have audio description.
* The audio description gives different information or inaccurate information.


## 1.3 Adaptable
Content’s structure and information must be able to be presented in different ways so that it can be perceived by all users through the software or devices they use, e.g. through a standard browser, a phone or computer screen, a Braille display, or a screen reader.

### 1.3.1 Info and Relationships (A)
#### Example fails:

* CSS was used to style an element to look like a heading but failed to use the proper HTML heading element.
* Images of text have been used as headings where the images are not contained within heading tags.
* CSS has been used to visually emphasise a phrase or word without conveying the emphasis using semantic markup.
* The id value referenced by an attribute on another element does not exist or is not unique in the document.
* A table using the axis attribute does not have a corresponding id value in a table header cell in the same table.
* White space characters have been used to visually lay out information.
* Scripted event handling has been added to a span, div, or img element (with or without keyboard support) so that it functions as a link.
* A layout table (that has been used only to visually lay out elements) uses th elements, a summary attribute, and/or a caption element.
* The pre element has been used to present structural relationships visually, e.g. columns or tables, that don’t exist in the content’s markup.
* A form visually presents labels for its controls, but does not use the label element to associate each label with its control.
* label elements are present, but they are not programmatically linked to the corresponding form controls.
* :before and/or :after CSS pseudo-elements and the content property have been used to insert non-decorative content.
* A table uses id and headers attributes but incorrectly associates one or more content cells to header cells.
* Table headers have not been marked up appropriately.
* The ARIA role="presentation" has been applied to an element whose purpose is to convey information and/or relationships in the content.

### 1.3.2 Meaningful Sequence (A)
#### Example fails:

* Unstyled reading order is different from the styled reading order in a way that could alter its meaning.
* Content laid out in a table that does not make sense when linearised (i.e. read left to right, row by row).
* White space has been used to lay out content in a table, to format a column, or to add decorative effects to text.

### 1.3.3 Sensory Characteristics (A)
#### Example fails:

* Information is conveyed using shape, size or position, but that information is not available by other means (e.g. text).
* Content has been identified and referred to only by its shape, size, position or orientation.
* An icon or other graphic is the only thing conveying information. For example, an icon is not enough: its meaning must be available another way, e.g. as text on the page or in an alt attribute.

## 1.4 Distinguishable
The following success criteria aim to make the web page’s presentation as legible as possible for people with disabilities.

### 1.4.1 Use of Color (A)
#### Example fails:

* A text alternative does not include information that is conveyed by colour differences in the image.
* Links are distinguished solely by colour with no alternative visual indication (such as underline or bolding), making it hard to differentiate between a link and body text.
* There is no non-coloured way to identify the required field or error field.

### 1.4.2 Audio Control (A)
#### Example fails:

* The sound does not turn off automatically within 3 seconds and there is no obvious way in the page to turn the sound off or pause it or control its volume.

### 1.4.3 Contrast (Minimum) (AA)
#### Example fails:

* For non-bold text smaller than 18 point (~24px) and bold text smaller than 14 point (~19px), the contrast ratio is less than 4.5:1 between the text (including images of text) and its background.
* For non-bold text that is at least 18 point (~24px) and bold text that is at least 14 point (~19px), the contrast ratio is less than 3:1 between text (and images of text) and the background behind the text.

### 1.4.4 Resizing Text (AA)
#### Example fails:

When zooming the page to 200% you notice:

* Text is obscured and made illegible.
* Form fields are obscured.
* Menu, buttons or links are obscured or disappear.
* Some elements are displayed on top of other elements such that they’re meaning changes or is difficult to determine.

### 1.4.5 Images of Text (AA)
#### Example fails:

* An image is used to display text in a way that could be accomplished using actual text and CSS.

## 2.1 Keyboard Accessible

### 2.1.1 Keyboard (A)
#### Example fails:

* You cannot move focus to clickable elements using the Tab key.
* Form controls cannot be selected or activated using the Tab and/or arrow keys.
* Links and buttons do not respond to Enter or the Space bar.
* You cannot activate a function (e.g. a video player or carousel control, etc.) that can be activated with a mouse.

### 2.1.2 No Keyboard Trap (A)
#### Example fails:

* Using the Tab key to move focus into a section of content, and not being able to move focus out of that section to reach other parts of the page.

## 2.2 Enough Time
People must be able to complete required tasks at their own individual pace. Either there are no time constraints or people are given enough additional time to complete their tasks. Alternatives or exceptions are provided for cases where this is not possible.

### 2.2.1 Timing Adjustable (A)
#### Example fails:

* The activity (reading or interacting) has a time limit, is not one of the allowed exceptions, and there is no opportunity, prior to engaging in the activity, to turn off or adjust the time limit, or to extend the time limit during the activity.

### 2.2.2 Pause, Stop, Hide (A)
#### Example fails:

* There is no mechanism to pause, stop or hide the moving, blinking, scrolling, or auto-updating content.

## 2.3 Seizures
Content must not be designed in a way that is known to cause seizures.

### 2.3.1 Three Flashes or Below Threshold (A)
#### Example fails:

* Content that flashes or blinks more than three times within any one-second period.

## 2.4 Navigable

### 2.4.1 Bypass Blocks (A)
#### Example fails:

* There is no mechanism to quickly navigate to the page’s main content while bypassing blocks of content that are repeated across other pages.

### 2.4.2 Page Titled (A)
#### Example fails:

* There is no title in the HTML source code.
* The HTML title is empty.
* The page’s title does not describe the purpose or topic of the page.
* The page’s title is not meaningful, e.g. “report.html”.
* The page’s title is placeholder text, e.g. “Untitled Page”.
* The page’s title is not unique: some other pages have the same title.

### 2.4.3 Focus Order (A)
#### Example fails:

* The Tab order does not follow logical relationships and sequences in the content.
* A dialog or menu is opened, but focus is not set to the dialog or menu, and it is not adjacent to the control that triggered it, thereby forcing the user to Tab through the content in between to reach the dialog or menu.
* Upon closing a dialog or menu, focus returns to the underlying document, but not to the control that initially triggered the dialog or menu, forcing the user to Tab through the document from the beginning to reach that point in the document from which they originally opened the dialog or menu.

### 2.4.4 Link Purpose (In Context) (A)
#### Example fails:

* A link contains only non-text content and its purpose is not conveyed by a meaningful text alternative or caption.

### 2.4.5 Multiple Ways (AA)
#### Example fails:

* Only one mechanism for finding content is provided.

### 2.4.6 Headings and Labels (AA)
#### Example fails:

* Headings do not describe the content of the sections of the page that they apply to.
* Labels do not describe or summarise their purpose and are not applied consistently.

### 2.4.7 Focus Visible (AA)
#### Example fails:

* Removing focus from an element as soon as it gets focus.
* Applying styles to an element in its unfocused state that hides the browser’s default focus indicator.

## 3.1 Readable
All text content must be readable and understandable.

### 3.1.1 Language of Page (A)
#### Example fails:

* The <html> tag does not have the lang attribute.
* The <html> tag has a lang attribute but its value identifies the wrong language.

### 3.1.2 Language of Parts (AA)
#### Example fails:

* No lang attribute is applied to an HTML element containing the text which is in a language different from the language of the page.

## 3.2 Predictable
Web pages must appear and work in a predictable way.

### 3.2.1 On Focus (A)
#### Example fails:

* Removing focus from an element as soon as it gets focus.
* Simply moving focus to or from an element on the page causes an unexpected change of context.
### 3.2.2 On Input (A)
#### Example fails:

* A form is submitted as a consequence of entering text into an input, checking a checkbox or radio button, or selecting a value from a list.
* A new window is launched without prior warning when someone selects a radio button or checkbox.
* Instructional material or warnings about changes in context are located after the component that triggers the change in context when its setting is changed, or is located such that a user won’t come across it before interacting with the component.

### 3.2.3 Consistent Navigation (AA)
#### Example fails:

* Recurring navigation items are not in the same relative order throughout the set of web pages.
* Recurring navigation items are not in the same position on the page.

### 3.2.4 Consistent Identification (AA)
#### Example fails:

* Different labels or icons have been used for the same function one or more pages within a website
* A form that performs the same function across multiple pages has a submit button that is labelled differently in different instances of the form.

## 3.3 Input Assistance
Web pages must be designed and written to help people avoid making mistakes when entering content, and notice and correct any mistakes they do make.

### 3.3.1 Error Identification (A)
#### Example fails:

* An error message did not appear when submitting a form with incorrect or missing data.
* The error message does not clearly identify which fields(s) are in error, and the nature of the error.
* An error message appears in a place that screen-reader users are unlikely to notice (e.g. following the “Submit” button).

### 3.3.2 Labels or Instructions (A)
#### Example fails:

* The field is visible but there is no visible label.
* Mandatory fields are not clearly marked.
* The label and form control are not adjacent to each other.
* Data must be entered in a specific format but the required format is not clear.

### 3.3.3 Error Suggestion (AA)
#### Example fails:

* A suggestion for correcting an error did not appear when submitting a form with an input error.
* An error message appeared but did not describe how the error could be corrected.

### 3.3.4 Error Prevention (Legal, Financial, Data) (AA)
#### Example fails:

* The page includes a form that allows users to make legal commitments or financial transactions, modify or delete data in a data storage system, or submit test responses, and none of the following conditions are met:
	* there is a way to edit or cancel or undo the submission after the fact; or,
	* input is checked for errors and an opportunity to correct the errors is provided; or,
	* input is presented for review and confirmation or correction before the transaction is committed.

## 4.1 Compatible
This test is to ensure that websites have maximum compatibility with current and future hardware and software, especially assistive technologies (ATs).

### 4.1.1 Parsing (A)
#### Example fails:

* There is incorrect use of start and end tags.
* An element is used where it is not allowed.
* There are duplicate attribute names on the same element.
* There are duplicate id attribute values.

### 4.1.2 Name, Role, Value (A)
#### Example fails:

* Instead of standard HTML controls, span and div elements have been used without suitable markup to programmatically identify the component’s role. For example, a checkbox may be created by using a span with an img element or CSS background image, but it will not be recognised as a checkbox by assitive technologies unless the ARIA role="checkbox" and aria-checked="true|false" attributes are applied.
* Non-text content has been dynamically updated on the page and the alternative no longer reflects the updated content, e.g. a picture of the minister has alternative text identifying the previous minister.
* input, select, and textarea elements do not have a label, e.g. a correctly associated label element, or properly configured aria-label, aria-labelledby, or title attribute.
* A control changes state, but its change in state is not made programmatically available.
* A link contains only an img element with an empty alt attribute.
* An iframe element is missing a title attribute with a descriptive name.

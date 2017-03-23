## Best practice notes
### Make content easy to read
* Develop the information from bite, to snack, to meal.
* Show the structure with an informative title, headings, and links.
* Break up the information with short sections, lists, paragraphs, and sentences.
* Write in plain language, with common words and active verbs.
* Use pronouns (like "I", "you" and "we").
* Aim for one idea per sentence.
* Aim for 25 or fewer words per sentence.
* Use simple contractions (like "can't" or "don't").
* Avoid Latin abbreviations (like "ie" and "eg")
* Use the full version of a name with the abbreviation or acronym in parenthesis after it, before using the abbreviation or acronym elsewhere in the content.
* Design for visual clarity.
* Do not use your Content Management System (CMS) to override the default Gov.UK styles.
* Ensure text descriptions convey the same information or purpose as the image itself

### Use helpful content structures
* Keep tables simple. Complex tables will not be understood by many people.
* Ensure forms are easy to understand and provide the information that people need to complete them
* Ensure error messages help people correct mistakes and successfully submit information
* Ensure headings help people locate and understand content
* Keep content clutter free and simple

## Provide content in accessible formats
* Consider using appropriate icons, images and video to supplement your text context - it will make your content easier to understand for the many people that struggle to process or understand text (people with dyslexia, on the autistic spectrum or have English as a second language)
* Pick the most appropriate format. HTML is more accessible than PDF
* If creating non-HTML (eg PDF and Word) make them as accessible as possible. Use a tool to check them for accessibility issues.
* Ensure alternative formats are available as not everyone has access to the internet (25% of disable people have never used the internet). Make sure there is a process in place that enable people to get content in large print, audio, braille, easy read and BSL.

## WCAG notes
### Level A
#### [1.1.1 Non-text content](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html)
All non-text information (e.g. photos, drawings, charts, graphs, icons, audio/video) must have an appropriate text equivalent. This is to ensure that information conveyed by non-text content is available in a text alternative so it available users that cannot see the image such as screen reader and braille users.

##### Required techniques:
* All images need an alt attribute
* Images that communicate meaningful information have equivalent text alternatives
* Decorative images have empty alt values
* Complex images such as infographics have longer equivalent text alternatives, ideally within the same page 

##### Common issues:
* The image is not a purely decorative image and does not have a text alternative.
* The text alternative does not convey the same information or function as the non-text content.
* An image uses colour differences to convey information, but the text alternative does not include the information conveyed by colour in the image.
* The text alternative is not an alternative, e.g. it is a filename or generic placeholder text.
* The alternative text is a duplication of content that is already in the content.

##### Useful resources:
* For best practice guidance, see [Requirements for providing text to act as an alternative for images](https://www.w3.org/TR/html51/semantics-embedded-content.html#alt-text).
* The W3C website also has a great [tutorial about alt text](https://www.w3.org/WAI/tutorials/images/), information about what you need to do with different types of images and an alt text decision tree.

#### [1.2.1 Audio-only and video-only](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-av-only-alt.html)
 * Provide text alternatives for multimedia content, to help people who are Deaf, hard of hearing, deaf-blind, blind or partially sighted understand its purpose or meaning.
 * Provide a transcript of the spoken dialogue and important sound effects in audio-only content.
 * Provide text descriptions of visual activity in video-only content.
#### [1.2.2 Captions](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-captions.html)
  * Provide captions for video content.
#### [1.2.3 Audio description or media alternative](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc.html)
  * Provide audio description for video content unless a transcript has already been provided.
#### [1.3.1 Info and relationships](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html)
  * Use HTML tables, lists and headings.
#### [1.3.3 Sensory characteristics](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html)
  * Do not rely on senses like sight and hearing to communicate information.
#### [2.1.1 Keyboard](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html)
  * Make sure everything can be used without a mouse.
#### [2.1.2 No keyboard trap](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-trapping.html)
  * Make sure keyboard users can navigate through content without getting stuck.
#### [2.4.2 Page title](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-title.html)
  * Give each page a unique and helpful title that reflects the h1 heading.
#### [2.4.4 Link purpose (in context)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-refs.html)
  * Write link text that is helpful and understandable.
#### [3.3.1 Error identification](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-identified.html)
  * Make it easy to identify form errors and fix them.

### Level AA
#### [1.2.5 Audio description (pre-recorded)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc-only.html)
  * Provide audio description for video content.
#### [2.4.6 Headings and labels](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html)
  * Make headings and labels useful and informative.
#### [3.1.2 Language of parts](https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-other-lang-id.html)
  * Identify changes in the written language of the page.


## Related Resources
* [WAI: Tips on Writing for Web Accessibility](https://www.w3.org/WAI/gettingstarted/tips/writing.html)
* [How to write accessible content](https://knowhownonprofit.org/how-to/how-to-write-accessible-web-content)
* [Design to Read: Guidelines for People Who Do Not Read Easily](http://uxpamagazine.org/people_who_do_not_read_easily/) - article
* [Design to Read: Designing for people who do not read easily](http://designtoread.com/) - website
* [plainlanguage.gov](http://www.plainlanguage.gov/)
* [Writing election information that everyone can read](http://civicdesign.org/writing-election-information-that-everyone-can-read/)
* [The Impact of Literacy on Usable and Accessible Electronic Voting](https://www.researchgate.net/publication/279447226_The_Impact_of_Literacy_on_Usable_and_Accessible_Electronic_Voting)
* [Plain language checklist](http://centerforplainlanguage.org/5-steps-to-plain-language/)
* [Plain English Campaign: Free guides](http://www.plainenglish.co.uk/free-guides.html)
* [How to write in plain English](http://www.plainenglish.co.uk/files/howto.pdf)
* [Accessibility checklist for web writers](http://4syllables.com.au/resources/accessibility-checklist/)
* [Accessibility evaluation for web writers](http://4syllables.com.au/articles/writers-accessibility-evaluation/)
* [WCAG 2.0 filtered by content role](http://code.viget.com/interactive-wcag/#responsibility=content&level=aaa)
* [NZGOVT: Web accessibility for content editors](http://govtnz.github.io/web-standards/guidance/quick-reference/a11y-content-editors.html)
* [Responsibility for accessible content](https://alastairc.ac/2007/07/responsibility-for-accessible-content/)

## Tools
* [Simple Writer](http://xkcd.com/simplewriter/)
* [Hemingway App](http://www.hemingwayapp.com/)
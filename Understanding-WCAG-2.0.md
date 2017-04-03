The [Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG20/) (known as WCAG 2.0) explain how to make online content easily accessible to everyone. They’re particularly focused on making content accessible to disabled users. 

The guidelines are written by accessibility specialists and disabled people at the [World Wide Web Consortium (W3C)](https://w3.org/).

By following the guidelines, you’ll create services that work for all users regardless of how they use the web.
## How the guidelines help you

The guidelines help you make content accessible to people with impairments to their:

* sight, including blind, partially sighted or colour blind people
* hearing, including people who are Deaf or hard of hearing
* mobility, including those who find it difficult to use a mouse or keyboard
* thinking and understanding, including people with dyslexia, autism or learning difficulties


They also help you think about the different ways people use the web, for example:

* using a keyboard instead of a mouse
* changing their browser settings to make content easier to read
* reading web content with a screen reader
* using voice commands to find their way around a website

## Meeting the 12 WCAG guidelines

WCAG sets out 3 levels of accessibility: basic (A), intermediate (AA) and advanced (AAA).

We’ve listed the relevant requirements for Levels A and AA. You need to meet all of these to meet the [minimum accessibility requirements] for services on GOV.UK.
### Provide text alternatives (guideline 1.1)

* Provide a text alternative (‘alt text’) for non-textual content like images, audio and video, to describe the content or convey the same information ([success criterion 1.1.1.](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html))

### Provide alternatives for audio and video (1.2)

You need to provide:

* a transcript or audio track to describe video content that has no sound (like an animation) - or a transcript for audio-only content ([success criterion 1.2.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-av-only-alt.html))
* subtitles for pre-recorded video with sound - this should include all dialogue and important sound effects ([success criterion 1.2.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-captions.html))
* a transcript for any video with sound, or an audio description version of the video ([success criterion 1.2.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc.html))
* subtitles for live video with sound ([success criterion 1.2.4](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-real-time-captions.html))
* an audio description for video content ([success criterion 1.2.5](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc-only.html))

### Create content that can be presented in different ways (1.3)

* Use elements like headings, lists and tables to structure content ([success criterion 1.3.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html))
* Make sure content can always be read in a logical order even when stylesheets are disabled ([success criterion 1.3.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-sequence.html))
* Don’t convey information or instructions by only referring to the colour, size, shape, sound or location of the content ([success criterion 1.3.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html))

### Make content easy for people to see and hear (1.4)

* Do not use colour as the only way to explain or distinguish something ([success criterion 1.4.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html))
* Give people a way to stop audio content if it plays automatically and lasts longer than 3 seconds, or give them a way to change the volume without changing their system settings ([success criterion 1.4.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html))
* Make sure that the colour of text contrasts clearly against its background colour ([success criterion 1.4.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html))
* Make sure it is possible to complete all tasks when text is resized up to 200% using a browser ([success criterion 1.4.4](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html))
* Do not use images that contain text ([success criterion 1.4.5](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-text-presentation.html))


### Make functionality work with a keyboard (2.1)

Make sure that:

* every task can be completed using a keyboard ([success criterion 2.1.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html))
* keyboard users don't get stuck when navigating through content ([success criterion 2.1.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-trapping.html))

### Give people enough time to read and use content (2.2)

Give people a way to:

* turn off or extend time limits ([success criterion 2.2.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-required-behaviors.html))
* stop content that updates frequently, blinks, or scrolls automatically ([success criterion 2.2.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-pause.html))

### Do not cause seizures (2.3)

* Do not use content that flashes more than three times a second ([success criterion 2.3.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/seizure-does-not-violate.html))

### Provide ways to help people navigate and find content (2.4)

* Give people a way to skip content that’s repeated on every page, like banners and navigation menus ([success criterion 	2.4.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html))
* Give every page a unique and helpful title that shows the purpose of the page ([success criterion 2.4.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-title.html))
* Make sure the order of your content is logical ([success criterion 2.4.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-order.html))
* Make sure the purpose of a link is obvious from either the link text or the surrounding content ([success criterion 2.4.4](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-refs.html))
* Unless a page is a step in a process, give people different ways of finding content (like searching or browsing links with a screen reader) ([success criterion 2.4.5](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-mult-loc.html))
* Provide headings and form labels that will help people find content and complete tasks ([success criterion 2.4.6](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html))
* Make sure that people using a keyboard to navigate can always see where they are on a page ([success criterion 2.4.7](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-visible.html))

### Make text readable and understandable (3.1)

* Make it clear what language the content is written in, for example so screen readers can choose the appropriate accent and pronunciation ([success criterion 3.1.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-doc-lang-id.html))

* Identify any content that isn’t written in the default language ([success criterion 3.1.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-other-lang-id.html))


### Make things appear and behave in consistent ways (3.2)

* Don’t make surprising things happen (for example opening a new window or tab) when someone focuses on something ([success criterion 3.2.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-receive-focus.html))

* Don’t make surprising things happen when someone interacts with content (like entering something in a form) ([success criterion 3.2.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-unpredictable-change.html))

* Make sure that navigation and search are consistent and predictable across your website ([success criterion 3.2.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-locations.html))

* Make sure that features like disclosure widgets are consistent across your website ([success criterion 3.2.4](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-functionality.html))

### Help people avoid and correct mistakes (3.3)

* Give an error message if someone makes a mistake, and make it clear where the mistake was made ([success criterion 3.3.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-identified.html))

* Use labels on forms to make it clear what information users need to enter, and give extra hints to help people avoid mistakes ([success criterion 3.3.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html))

* If someone makes a mistake, give them suggestions on how to correct it (if it doesn’t affect security) ([success criterion 3.3.3](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-suggestions.html))

* Give people a way to review and check the information they’ve entered, and to correct any mistakes they’ve made ([success criterion 3.3.4](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-reversible.html))



### Make content work with different browsers and assistive technologies (4.1)

* Make sure there are no coding errors that might stop browsers and assistive technologies working together ([success criterion 4.1.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html))

* Make sure your code lets assistive technologies know what every feature is for and what state it’s currently in ([success criterion 4.1.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-rsv.html))


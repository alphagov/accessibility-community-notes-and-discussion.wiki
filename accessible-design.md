## Notes for people designing service and interfaces

This is a work in progress - there is more to add!

### Best practices by type of design
#### Graphic design
* Design page text with sufficient contrast - colour contrast between foreground and background is sufficiently strong (text and form borders). 
* Text is never aligned justified
* Line spacing between lines of text should be at least a space-and-a-half depending on text size
* Spaces between paragraphs should be at least 1.5x larger than line height
* Default text size should be too small
* Do not use text in images
* Headings should visually reflect their level (h1, h2 etc.).
* Links should be easily detectable when visually scanning the page.
* Colour or shape should not be used as the only means of conveying information.
* Logical chunks of content should be grouped together visually.

#### Interaction design
* Text should be able to dynamically resize without requiring the user to scroll horizontally
* It should be possible to zoom content without loss of display or function.
* Interactive components should look and feel the same wherever they're used.
* The placement of components that appear on multiple pages should be consistent - this is especially important for screen magnification user who cannot only see part of the viewport
* It should be easy to tell which interactive element currently has keyboard focus.
* All functionality that is available when using a mouse is also available when using a keyboard - and is just as usable.
* Consider how people who can't see will interact with dynamic content. If new content appears on the screen - this either needs to be made available to a user that can't see the screen by being notified of it (using WAI-ARIA) or by focus being moved to the new content.
* Forms should be submitted by activating a button.
* Audio/video should be controlled on demand.
* We follow the principles of progressive enhancement - how does the non-js version look/work?

#### Service Design
* Users are able to communicate (receive and send) using their preferred channel (web form, web chat, video, phone, face to face, print (standard and large print) and language (easy read, BSL)

### Strategies for Accessible Design
There are four main strategies for Accessible Design:

* design for most users without modifications,
* design for easy adaptation to different users,
* complementary design providing alternative approaches for contradictory accessibility requirements of users,
* design with a view to connect seamlessly to assistive technology.

http://mandate376.standards.eu/planning-procurement/key-principles-accessible-procurement

### An Accessible Design Maturity Continuum

#### 1. No Conscious Design
Accessibility isn’t recognized in the design process. Any accessibility happens by chance.

#### 2. Style
Efforts are limited to addition of a few cosmetic accessibility features, with little positive impact on users.

#### 3. Function and Form
Focus is on following accessibility guidelines in order to achieve technical compliance. Improvements are made, but users are not directly part of the accessible design process.

#### 4. Problem Solving
A more strategic process of researching and designing solutions to support accessible task completion, but still within a pre-defined design concept.

#### 5. Framing
Accessibility and diversity are integrated into the design process, driving creative thought and sparking innovation.

https://www.paciellogroup.com/blog/2014/06/accessibility-maturity-continuum/

### Principles of Universal design

#### Principle 1: Equitable Use
The design is useful and marketable to people with diverse abilities.

#### Principle 2: Flexibility in Use
The design accommodates a wide range of individual preferences and abilities.

#### Principle 3: Simple and Intuitive Use
Use of the design is easy to understand, regardless of the user's experience, knowledge, language skills, or current concentration level.

#### Principle 4: Perceptible Information
The design communicates necessary information effectively to the user, regardless of ambient conditions or the user's sensory abilities.

#### Principle 5: Tolerance for Error
The design minimizes hazards and the adverse consequences of accidental or unintended actions.

#### Principle 6: Low Physical Effort
The design can be used efficiently and comfortably and with a minimum of fatigue.

#### Principle 7: Size and Space for Approach and Use
Appropriate size and space is provided for approach, reach, manipulation, and use regardless of user's body size, posture, or mobility.

http://universaldesign.ie/What-is-Universal-Design/The-7-Principles/

### Accessible UX Principle and Guidelines

#### People First: Designing for differences
People are the first consideration, and sites are designed with the needs of everyone in the audience in mind.

* Know your audience. (familiarise yourself with accessibility personas and with full range of human capability)

#### Clear Purpose: Well-defined goals
People enjoy products that are designed for the audience and guided by a defined purpose and goals.

* Start with purpose and goals. 
* Design for clarity and simplicity. 
* Think “accessibility first.”
* Make templates accessible. 
* Choose an accessibility strategy.

#### Solid Structure: Built to standards
People feel confident using the design because it is stable, robust, and secure.

* Code content to be machine-readable.
* Code to standards.
* Use standard web technologies.
* Organize code for clarity and flow.
* Use stylesheets to separate content and presentation.
* Use semantic markup for content.

#### Easy Interaction: Everything works
People can use the product across all modes of interaction and operating with a broad range of devices.

* Identify and describe interactive elements. Use basic HTML codes correctly.
* Use WAI-ARIA for complex elements.
* Use features of the technology platform. 
* Provide accessible instructions and feedback. 
* Support keyboard interaction.
* Make controls large enough to operate easily. 
* Let users control the operation of the interface. 
* Design for contingencies.
* Allow users to request more time.

#### Helpful Wayfinding: Guides users
People can navigate a site, feature, or page following self-explanatory signposts.

* Create consistent cues for orientation and navigation. 
* Present things that are the same in the same way. 
* Differentiate things that are different.
* Provide orientation cues.
* Provide clear landmarks within the page. 
* Provide alternative ways to navigate.

#### Clean Presentation: Visual design supports meaning
People can perceive and understand elements in the design.

* Design simply.
* Minimize distracting clutter.
* Design for customization of the display.
* Support customization through the browser.
* Design content for easy comprehension.
* Use color contrast to separate foreground from background.
* Use visual and semantic white space. 
* Provide enough space between lines of text. 
* Use clean typography.

#### Plain Language: Creates a conversation
People can read, understand, and use the information.

* Write for your audience.
* Follow plain language guidelines for writing content.
* Support users through their tasks.
* Structure the whole page for scanning and understanding.
* Write sentences and paragraphs for easy scanning.
* Write helpful links.
* Use language your audience is familiar with, or provide definitions.
* Provide plain language summaries of complex content. 
* Don’t rely on readability formulas.
* Usability test your content.

#### Accessible Media: Supports all senses
People can understand and use information contained in media, such as images, audio, video, animation, and presentations.

* Don’t use only color to communicate meaning.
* Provide instructions without relying on visual cues. 
* Describe the content or meaning of images.
* Provide captions and descriptions for video.
* Format captions to enhance meaning.
* Provide alternatives to time-based media.
* Use dynamic elements carefully.
* Make presentations accessible.

http://rosenfeldmedia.com/books/a-web-for-everyone/

## WCAG success criteria most relevant to design
### Level A
#### [1.3.1 Info and relationships](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html)

#### [1.3.3 Sensory characteristics](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html)

#### [1.4.1 Use of Colour](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-without-color.html)
Colour must not be the only thing that identifies or differentiates a piece of informative content. This ensures that people who are unable to see colours, and people who have difficulty distinguishing different colours, can still tell different pieces of content apart.
##### Requirements
* When rendered in monochrome, information does not disappear.
* Text identified by colour as having special meaning has another indicator - a visible border and label, underline or other visual effect.
* Information graphics and charts that use colour as a key also provide distinctive non-colour differences - hatching patterns or directly applied labels.
##### Common issues
* Graphics and charts use colours without redundant patterns or size differences.
* Colour-coding text or backgrounds to indicate essential content, pass/fail categorisation, etc.
* Links are only distinguished from plain text by colour
##### Useful resources
* TBC

#### [1.4.2 Audio control](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html)

#### [2.1.1 Keyboard](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html)

#### [2.1.2 No keyboard trap](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-trapping.html)

#### [2.2.2 Pause, stop, hide](https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-pause.html)

#### [2.3.1 Three flashes](https://www.w3.org/TR/UNDERSTANDING-WCAG20/seizure-does-not-violate.html)

#### [2.4.1 Bypass blocks](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html)

#### [3.2.1  On Focus](http://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-receive-focus.html)
When a keyboard user focuses on a control it must not cause a change of context, such as loading a new page/tab. This stops unexpected things happening without screen reader and screen magnifer users being aware of it.
##### Requirements
* `focus` events do not cause navigation, nor form submission
* components that respond to `focus` do not initiate a "focus trap", where it is impossible or unclear how to navigate out of the component using the keyboard.
##### Common issues
* Dropdown menus trigger navigation as the user tabs between options
* Javascript triggers navigation when a user is merely leaving a form control
* focus is moved by script in ways that surprise the user
##### Useful resources
* TBC

#### [3.2.2  On Input](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-unpredictable-change.html)
Changing the setting of any user interface component does not automatically cause a change of context unless the user has been advised of the behaviour before using the component.
##### Requirements
* Users can predict what a control such as a button or drop-down menu will do
* User interface components built with javascript have adequate and accurate ARIA labelling.
##### Common issues
* Controls built with javascript lack appropriate ARIA information
* Form controls are used to trigger navigation without an explicit submit step, and without warning
##### Useful resources
[Using ARIA](https://w3c.github.io/using-aria/)

#### [3.3.1 Error identification](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-identified.html)

#### [3.3.2 Labels or instructions](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html)

### Level AA
#### [1.4.3 Contrast minimum](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)

#### [1.4.4 Resize text](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html)

#### [1.4.5 Images of text](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-text-presentation.html)

#### [2.4.5 Multiple ways](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-mult-loc.html)

#### [2.4.6 Headings and labels](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html)

#### [2.4.7 Focus visible](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-visible.html)

#### [3.2.3 Consistent navigation](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-locations.html)

#### [3.2.4 Consistent identification](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-functionality.html)

#### [3.3.3 Error suggestion](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-suggestions.html)









## Related Resources
* [How to design for accessibility](http://www.bbc.co.uk/gel/guidelines/how-to-design-for-accessibility)
* [BBC: Accessibility, News and Designers](https://bbc-news.github.io/accessibility-news-and-you/accessibility-news-and-designers)
* [NZGOVT: Web accessibility for designers](http://govtnz.github.io/web-standards/guidance/quick-reference/a11y-designers.html)
* [WAI: Tips on Designing for Web Accessibility](https://www.w3.org/WAI/gettingstarted/tips/designing.html)
* [WebAIM: Web Accessibility for Designers](http://webaim.org/resources/designers/)
* [7 Things Every Designer Needs to Know about Accessibility](https://medium.com/salesforce-ux/7-things-every-designer-needs-to-know-about-accessibility-64f105f0881b#.7slpobstz)
* [Designing accessible products](https://uxdesign.cc/designing-accessible-products-e8aa79b55ebc)
* [Design Before Code: Thinking About Accessibility from the Ground Up – Part 1](https://www.deque.com/blog/design-code-thinking-accessibility-ground/)
* [Design Before Code: Thinking About Accessibility from the Ground Up – Part 2](https://www.deque.com/blog/design-before-code-part-2/)
* [5 Things UX and Visual Designers Can Do to Get Started with Accessibility](https://www.deque.com/blog/5-ux-visual-designers-started-accessibility/?utm_campaign=Deque%20Blog&utm_content=30386958&utm_medium=social&utm_source=twitter)
* [Voxmedia Accessibility Guidelines: Designers](http://accessibility.voxmedia.com/#designers)
* [NDA: Designer's introduction and index](http://universaldesign.ie/Technology-ICT/Web-accessibility-techniques/Designer-s-introduction-and-index/)
* [Access Iq: Design](http://www.accessiq.org/create/design)
* [Google: Material Design - Accessibility](https://material.io/guidelines/usability/accessibility.html)
* [WCAG 2.0 filtered by design role](http://code.viget.com/interactive-wcag/#responsibility=design&level=aaa)
* [WCAG 2.0 filtered by UX role](http://code.viget.com/interactive-wcag/#responsibility=ux&level=aaa)

### Font size / Typography
* [The 100% easy-2-read standard](https://ia.net/topics/100e2r/)
* [Your Body Text Is Too Small](https://blog.marvelapp.com/body-text-small/)
* Images have alternative text (so if you can't see the image you can still read the text).
* Text re-sizes according to user preference. 
* Headings are correctly used (they're not just ordinary text made to look big and bold).
* Headings correctly convey section structure.
 * Tables are used for laying out tabular information and have proper headings and summaries.
* Groups of related items are marked up as lists (ordered or unordered as appropriate). 
* Forms use correct markup so labels, hints and errors are associated with correct fields.
* Visual presentation is defined in 'stylesheets' and is not embedded in the pages.
* Most appropriate HTML elements are used for content and interactive elements
* Information that is communicated visually is also provided in code (so can be announced by screen readers)
* Everything works with a keyboard, with no keyboard traps
* Everything works with touch.
* HTML sectioning elements are used to structure landmark chunks of the page.

## Follow WCAG
### Level A
* [1.1.1 Non-text content](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html)
* [1.3.1 Info and relationships](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html)
* [1.3.2 Meaningful sequence](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-sequence.html)
#### [2.1.1 Keyboard](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html)
It must be possible to complete all tasks using a keyboard, including follow links, complete and submit forms, control audio/video playback, and interact with content. This ensures that tasks can be completed successfully by people who do not use a mouse because of a mobility impairment like Motor Neurone Disease, paralysis or Parkinson's Disease.
##### Requirements
* All functionality is usable with a keyboard.
##### Common issues
* An interactive element like a link cannot be focused on with a keyboard because it does not use the proper HTML markup (```<a>```);
* An interactive element like a button cannot be activated using the keyboard because it does not use the proper HTML markup (```<button>```).
##### Useful resources
* TBC
#### [2.1.2 No keyboard trap](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-trapping.html)
If it's possible to focus on an element using the keyboard it must also be possible to move focus away from it using the keyboard. This ensures that keyboard users do not get trapped on any part of the page.
##### Requirements
* TBC
##### Common issues
* TBC
##### Useful resources
* TBC
* [2.4.1 Bypass blocks](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html)
* [2.4.2 Page title](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-title.html)
* [2.4.3 Focus order](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-order.html)
* [3.1.1 Language of page](https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-doc-lang-id.html)
* [3.3.2 Labels or instructions](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html)
* [4.4.1 Parsing](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html)
* [4.1.2 Name, role, value](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-rsv.html)

### Level AA
* [1.4.3 Contrast minimum](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)
* [1.4.4 Resize text](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html)
* [1.4.5 Images of text](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-text-presentation.html)
* [2.4.5 Multiple ways](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-mult-loc.html)
* [2.4.6 Headings and labels](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html)
* [2.4.7 Focus visible](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-visible.html)
* [3.2.4 Consistent identification](https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-functionality.html)

## Related resources
* [egghead.io: Start Building Accessible Web Applications Today (VIDEO)](https://egghead.io/courses/start-building-accessible-web-applications-today)
* [WAI: Tips on Developing for Web Accessibility](https://www.w3.org/WAI/gettingstarted/tips/developing.html)
* [Writing HTML with accessibility in mind](https://medium.com/@matuzo/writing-html-with-accessibility-in-mind-a62026493412#.klmu8kg4r)
* [CSS, Accessibility, and You VIDEO](https://teamtreehouse.com/library/css-accessibility-and-you)
* [html5accessibility.com/tests/](http://www.html5accessibility.com/tests/)
* [html5accessibility.com/tests/roles-land](http://www.html5accessibility.com/tests/roles-land.html)
* [html5accessibility.com/tests/structural-elements](http://www.html5accessibility.com/tests/structural-elements.html)
* [The ARIA Role Matrices](http://whatsock.com/training/matrices/)
* [HTML Best Practices](http://html.cita.illinois.edu/)
* [WCAG 2.0 filtered by Dev role](http://code.viget.com/interactive-wcag/#responsibility=dev&level=aaa)
* [WCAG 2.0 filtered by Frontend Dev role](http://code.viget.com/interactive-wcag/#responsibility=fed&level=aaa)
* [IBM Va11yS: Verified Accessibility Samples](https://ibma.github.io/Va11yS/)
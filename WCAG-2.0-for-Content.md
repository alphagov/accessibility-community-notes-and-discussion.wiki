## WCAG success criteria relevant to people creating content
### Level A
#### [1.1.1 Non-text content](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html)
All non-text content like images, charts, icons and infographics, must have an appropriate text equivalent. This ensures that information conveyed by non-text content is available to people who cannot see it, like screen reader users.
##### Requirements
* Images (like logos and icons) that communicate information have short text descriptions;
* Editorial images that support the text around them have short descriptions;
* Images (like infographics, charts and diagrams) that communicate complex information also have longer text descriptions within the same page;
* Decorative images have empty text descriptions.
##### Common issues
* The image communicates information but does not have a text description;
* The text description does not communicate the same information as the image;
* The image has a text description but, like a placeholder or file name, it does not communicate the information in the image;
* The image has a text description that is an exact duplication of content elsewhere on the page.
##### Useful resources
* [W3C Requirements for providing text to act as an alternative for images](https://www.w3.org/TR/html51/semantics-embedded-content.html#alt-text)
* [W3C Alt text decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/)
#### [1.2.1 Audio-only and video-only](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-av-only-alt.html)
All content that is audio-only like a podcast, or video-only like a silent movie, must have a text description or an audio description. This ensures that information communicated for sight and sound is available to people who cannot see or hear.
##### Requirements
* Audio only content that communicates information (like a podcast) has a text transcript;
* Video-only content that communicates information (like a silent movie) has a text transcript that describes the video or a audio description.
##### Common issues
* Audio-only content that communicates information does not have a text transcript;
* Video-only content that communicates information does not have a text transcript or an audio description;
* The text transcript for audio-only content does not include all spoken dialogue and sound effects;
* The text transcript for video-only content does not include descriptions of all important visual information;
* The text transcript for audio-only or video-only content is not clearly labelled as such.
* The audio description for video-only content does not include descriptions of all important visual information;
##### Useful resources
* [What are transcripts?](https://www.nomensa.com/blog/2010/what-are-transcripts/)

#### [1.2.2 Captions](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-captions.html)
Video content like instructional videos, promotions and interviews, must have captions that are synchronised with the audio content of the video. This ensures that the information communicated by the audio part of the video is available to people who cannot hear it.
##### Requirements
* All video content has captions that are synchronised with the audio content of the video;
* Captions include all the spoken dialogue and important sound effects from the audio part of the video.
##### Common issues
* The video does not have synchronised captions;
* The video has captions but they do not include all the spoken dialogue and important sound effects from the audio content of the video;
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
* The audio description does not describe important information communicated visually in the video;
* The text alternative does not describe important information communicated visually in the video;
* The audio description is not synchronised to complement the audio content of the video.
##### Useful resources
* [What is audio description?](https://www.nomensa.com/blog/2010/what-is-audio-description)
#### [1.3.1 Info and relationships](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html)
When content structures like tables, lists and headings are communicated visually, they must also be communicated in ways that assistive technologies can understand. This ensures that content structures are available to screen reader, screen magnifier and speech recognition tool users.
##### Requirements
* Tabular data is presented using proper HTML markup (```<table>```, ```<tr>```, ```<th>```, and ```<td>``` elements);
* Lists of items are presented using proper HTML markup (```<ul>```, ```<ol>```, and ```<li>``` elements);
* Headings are presented using proper HTML markup (```<h1>``` through ```<h6>``` elements).
##### Common issues
* Table headings are not used correctly
* A list of items is presented using line breaks to separate each item - the proper HTML markup has not been used;
* Headings are created without using the correct markup, for example ```<strong>``` instead of ```<h3>```
* Headings use the proper HTML markup, but do not accurately represent the hierarchy of content on the page (starting with ```<h1>```, then ```<h2>``` for each section, ```<h3>``` for each sub-section and so on).
##### Useful resources
* [Using HTML headings](https://www.nomensa.com/blog/2010/using-html-headings)
* [Using HTML lists](https://www.nomensa.com/blog/2011/using-html-lists)
* [Tables, more than just rows and columns](https://www.nomensa.com/blog/2008/tables-more-than-just-rows-and-cells)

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
#### [2.4.2 Page title](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-title.html)
Each page must have a unique title that indicates its topic or purpose. This ensures that people can quickly orientate themselves within the service and identify the purpose of the page without interpreting its entire contents.
##### Requirements
* Each page has a title that is unique within the service;
* Each page has a title that indicates its topic or purpose.
##### Common issues
* The page title is not unique within the service;
* The page title does not indicate its topic or purpose;
* The title does not indicate the page is part of a service on Gov.UK.
##### Useful resources
* [How to write better page titles](https://www.nomensa.com/blog/2013/how-to-write-better-page-titles)
#### [2.4.4 Link purpose (in context)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-refs.html)
The purpose of every link must be clear from its link text, or its link text plus associated content if assistive technologies recognise the association. This ensures that screen reader users can understand the purpose of links without reading nearby content, and that speech recognition users can target links accurately using voice commands.
##### Requirements
* Link text clearly indicates the purpose of the link;
* Multiple links that point to the same destination have the same link text.
##### Common issues
* A link has text that does not indicate its purpose;
* A link points to the same destination as another link, but uses different link text;
* A link points to a unique destination, but uses the same text as other links;
* A link has text that depends on nearby content to be understood, but that content is not automatically identified by assistive technologies.
##### Useful resources
* [Writing good link text](https://www.nomensa.com/blog/2011/writing-good-link-text)
* [GOV.UK: Using links in content](https://www.gov.uk/guidance/content-design/links#using-links-in-content)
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
* Multiple errors occur, but no summary is provided.
##### Useful resources
* TBC
### Level AA
#### [1.2.4 Captions (live)](https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-real-time-captions.html)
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
##### Common issues
* A video includes important visual information but does not have audio description;
* The audio description does not describe important information communicated visually in the video;
* The audio description is not synchronised to complement the audio content of the video.
##### Useful resources
* [What is audio description?](https://www.nomensa.com/blog/2010/what-is-audio-description)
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
#### [3.1.2 Language of parts](https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-other-lang-id.html)
When content is displayed in a language that is different from the primary language of the page, it must be indicated in a way that assistive technologies understand. This ensures that screen readers switch to the appropriate accent and pronunciation for that language.
##### Requirements
* Content that is written in a different language from the primary language of the page, is identified using HTML (the lang attribute).
##### Common issues
* Content uses a different language, but the change in language is not identified in the HTML;
* Content uses a different language, and the wrong language is identified in the HTML.
##### Useful resources
* [Using the HTML lang attribute](https://www.paciellogroup.com/blog/2016/06/using-the-html-lang-attribute/)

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

#### [3.3.3 Error suggestion](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-suggestions.html)
When an error is detected, suggestions for correcting the issue must be provided unless the suggestion comprimises security. This helps everyone resolve issues more easily, but especially people with cognitive disabilities who find processing information difficult.
##### Requirements
* When an error is detected, a suggestion is provided to help the user correct the issue.
##### Common issues
* An error is detected and the user is notified, but no suggestion is given to help them resolve it;
* A login error is detected and a suggestion is provided, but it comprimises security by revelaing that a particular username exists.
##### Useful resources
* TBC.
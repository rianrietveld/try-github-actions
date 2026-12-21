---
title: Mark required form fields
layout: default
parent: Required fields
nav_order: 2
description: Clearly indicate to the user if a form field is required.
---

# Option 1: Marking only the required form fields

Clearly indicate to the user whether a form field is required. Inform the user above the form how the fields are marked.

If you choose to mark the required field, include  the text '(required)', or an equivalent, in the label for required fields.

A required field indicator can be:
- The text '(required)'.
- An asterisk (\*). If you use an asterisk, explain this above the form. An asterisk on the form field alone is not sufficient; not everyone has this prior knowledge.

## Example

<figure>
    <img src="https://wpaccessibility.org/assets/images/mark-required-form-fields.png" alt="Screenshot form indicating required fields">
    <figcaption>
    In this screenshot: Above the form the text: "*" indicates required fields.
    This information is also in the label text: Your name *.
    </figcaption>
</figure>

<div class="callout callout-alert">
<p>
<strong>Note for developers</strong>: screen readers have specific needs for discovering required fields. Read <a href="https://developer.wordpress.org/accessibility/topics/forms/required/required-screen-readers/">Mark if a form field is required for screen readers</a> about how to do this.
</p>
</div>

## Resources


### WCAG Success Criteria for required fields

By indicating required fields, you meet WCAG success criterion [3.3.2 Labels or Instructions (Level A)](https://www.w3.org/WAI/WCAG22/quickref/#labels-or-instructions).


### Related pages in this documentation

- [Option 2: Marking only the optional form fields](https://developer.wordpress.org/accessibility/topics/forms/required/mark-optional-fields/) in Standards and best practice, Web forms.
- [Indicate required fields for screen readers](https://developer.wordpress.org/accessibility/topics/forms/required/required-screen-readers/) in Standards and best practice, Web forms.


### Indication of required fields in WordPress form plugins

Gravity Forms adds the possibility to select "Required" with each form field. In the form settings you can choose the type of Required Field Indicator. The explanation of this indicator is added automatically above the form.

<div class="callout callout-info">
<p>
<strong>Help wanted:</strong> We want to invite people familiar with form plugins to help us add instructions for WordPress form plugins, including options, settings, and screenshots.
Please <a href="https://developer.wordpress.org/accessibility/about/contact/">contact us</a> if you want to help us with this additional content.
</p>
</div>


### Other resources

- [Guidelines for web forms (Dutch content)](https://nldesignsystem.nl/richtlijnen/formulieren/) by the NL Design System.
- [Optimizing Form Design: Marking Required and Optional Fields in a Better Way](https://uxdworld.com/form-design-required-and-optional-fields/) by Faizan Ahmed on UX Design World.

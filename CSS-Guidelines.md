## Contents

<!-- TOC -->

- [Contents](#contents)
- [Guidelines](#guidelines)
   - [Refracture](#refracture)
   - [kebab-case](#kebab-case)
   - [Global Styles & Utility Classes](#global-styles--utility-classes)
   - [Use the :host Selector](#use-the-host-selector)
   - [Use CSS Variables for Colors,...](#use-css-variables-for-colors)
   - [Font Awesome Icon Font](#font-awesome-icon-font)
      - [Button with Icon example](#button-with-icon-example)
   - [Montserrat Font](#montserrat-font)
- [Styleguides](#styleguides)
   - [Buttons](#buttons)
   - [Forms](#forms)
   - [Utilities](#utilities)
   - [Modules](#modules)
- [Further Reads](#further-reads)
   - [Mozilla's MDN CSS Guidelines](#mozillas-mdn-css-guidelines)
   - [Mozilla's Organizing your CSS Hints](#mozillas-organizing-your-css-hints)
   - [Storytelling CSS Class Names](#storytelling-css-class-names)

<!-- /TOC -->

## Guidelines

### Refactor
While & after writing CSS, refactor and try to make the structure and the naming clear. Rename stuff and add comments if that is not the case. Don't create pull requests on develop-branch for stuff that needs to be refactor!

---

### kebab-case
Use kebab-case styling for class names. Make sure your class names are clear and understandable!

---

### Global Styles & Utility Classes
Check if some of the properties you wrote in your components could be needed somewhere else.

Global Styles are structured in:
- Global CSS Variables
- Document & Body
- Text, Headlines, Plain HTML Elements
- Buttons and Forms
- Utilities
- Modules

Place them at the top of your components css file and write a comment to point out which part should be put to global styles.css.

Check the [Modules](#modules) & [Utilities](#utilities) for examples and available classes!

---

### Use the :host Selector
Every Component you create will automatically create the wrapping element in the HTML (e.g.: `<app-component>`). To give this wrapper some styling, use the `:host` selector in your components CSS file. No need to use an extra `div.wrapper` or something!

Hint: Inspect the markup of your component, if something can be restructured.

---

### Use CSS Variables for Colors,...
By declaring CSS Variables we can easily change the primary color or the font-family in the whole project or the whole component.

So whenever you use a color, or a specify font-size, or a font, or some other property that can be used globaly, declare a variable for it!

You can declare variables to the `:host` Selector. So you can use the variable in the whole component (because everything is a child of the host in your Component).

Check the `:root` in `/src/styles.css` to see all global Variables you can already use.

---

### Font Awesome Icon Font
The Font Awesome Icon font is already integrated as an icon font. That means you can set `font-family: "Font Awesome 5 Free";` and letters will turn into icons. Check the [Font Awesome Gallery](https://fontawesome.com/icons?d=gallery&m=free) to see all icons. Choose one and use the HTML right unter the Headline to paste the Icon.

#### Button with Icon example

This will show the Join Button in the Task List.

```HTML
<button class="button outlined round">
   <i class="fas fa-plus"></i><span>Join</span>
</button>
```

---

### Montserrat Font

The Montserrat Font is included from Google Fonts and added to the body. That means you don't have to set it anywhere else.

But please use the correct font-weight:

```css
font-weight: 300; /* regular (standard) */
font-weight: 500; /* medium */
font-weight: 600; /* semi-bold */
font-weight: 700; /* bold */
```

__Warning__: Actually we use the `light` style as regular, while regular would actually be `400`. But `400` looks like shit (at least in Firefox), so we decided not to use it.

---

## Styleguides

### Buttons
Buttons might be `button` or `a`-Elements with an optional `i.fa` (Fontawesome-Icon) inside. If that is the case the caption needs to be in a `span`-Element. 

The `.button`-class enables the styling, so that `a` & `button` can be used for other cases too.

The default-behaviour of the `.button` can be extended with `.outlined` & `.round`.

```html
<button type="submit" class="button outlined round">
   <i class="fas fa-plus"></i><span>Join</span>
</button>
```

Add the `.caption-mobile-hidden` class to only show the Icon for mobile Screens.

---

### Forms

- Input Elements & Textareas are styled by default.
- Use placeholders.
- Wrap Input Elements in a label-tag to make sure spacing is right. Add a .form-rule for errors.
- Use a button.button[type="submit"] as Submit button.

```html
<form>
   <label>
      <input type="text" placeholder="Name" required>
      <span class="form-rule" *ngIf="conditions">Errormessage</span>
   </label>
   <button type="submit" class="button">
      <i class="fa fa-check"></i><span>Submit</span>
   </button>
</form>
```

---

### Utilities
- `.unstyled-list`
- `.display-flex` with standard-behaviour `align-items: center` to make a fast flex-row.
- `.text-center`
- `.top-right-icons` absolute positioned div in the top right of `.card`s. Should contain button Elements with  i.fa-icon Elements inside. Make sure this area won't overlap content!

---

### Modules
- `.container` positions Content in the middle of the page with a maximum width.
- `.card` adds background for different content sections. Usually inside or together with a .container
   - `.card-list > .card` makes it ready to use in `flex` or `grid`. And adds a hover-state, because usually there is an interaction in `.card-list`.
   - `.card` inside `.card` looks like a TaskListItem.
- `.user-image` containing an image or an font-awesome icon as placeholder
   - change the size via font-size on `.user-image`
   - or change height, width & font-size to get more control over placeholder-icon size

Put these classes at the start of your .css File in an extra Section and give us a hint. We will take care, that those classes will be available globally by placing them in the `/src/styles.css` file. Check this file to get an idea what is already available.

---

## Further Reads

### Mozilla's MDN CSS Guidelines

There are some basic guidelines for CSS coding in Mozilla's MDN. These are the rules they set up for writing CSS in their documentation to help everyone understand the documentations better. Please read the whole page from the Headline [Use flexible/relative units](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Use_flexiblerelative_units).

These points they mention are important for our CSS:
* [Use flexible/relative units](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Use_flexiblerelative_units)
* [Plan your CSS — avoid overriding](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Plan_your_CSS_%E2%80%94_avoid_overriding)
* [Use expanded syntax](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Use_expanded_syntax)
*  [Favor longhand rules over terse shorthand](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Favor_longhand_rules_over_terse_shorthand) 
*  [CSS comments](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#CSS_comments) 
*  [Don't use !important](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Don't_use_!important) 
*  [Use "mobile first" media queries](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Use_mobile_first_media_queries) 
*  [Put multiple selectors on separate lines](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Guidelines/Code_guidelines/CSS#Put_multiple_selectors_on_separate_lines) 

---

### Mozilla's _Organizing your CSS_ Hints

There is another nice read there about [Creating logical sections in your stylesheet](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Organizing#Create_logical_sections_in_your_stylesheet). Read that section, and the whole page if you want ;)

---

### Storytelling CSS Class Names

This is not a convetion yet. But still interessting.

[Storytelling CSS Class Names on Medium](https://medium.com/@elad/storytelling-css-class-names-887a78798f07)

---

&copy; [LSD Team](https://github.com/codecampleipzig/communic/projects/1)
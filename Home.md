# ﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿AMP Standards & Coding Guidelines

This document is aimed at anyone involved in the process of building AMP pages and components for Philips AEM-powered websites. This guide is an AMP-specific supplement to the [general UI framework guidelines](https://github.com/tclaeys/philips-fe-ui-framework/wiki). Due to AMP web pages having significantly different output compared to normal web pages, specific guidelines and coding standards apply that are discussed here.

## About AMP

**AMP**, **A**ccelerated **M**obile **P**ages, is an open source initiative by Google to speed up the rendering of web pages on mobile. AMP accomplishes this by creating a new standard, the AMP standard, for creating web pages that differ from normal web pages.  The AMP standard enforces a performance-friendly way to develop web pages. Examples of AMP standards that help with performance are:

- Maximum CSS per page is 50KB and always inline in the head of the document
- No custom JS is allowed, other than the use of standard AMP components
- All images are lazy loaded

To learn more about AMP, please visit the [AMP project's homepage](https://www.ampproject.org/).


## Styleguide and atomics

When coding AMP pages and components, it is of vital importance to understand both the AMP standard itself, and the reusables offered by the Philips-specific atomics.

Similar to our [normal atomics page](https://www.componentlibrary.philips.com/themes/corporate-blue.html), we maintain a separate [AMP atomics page](https://tst.philips.com/content/component-librarypreviewfoundation/en_GB/themes/atomicpage/atomic-blue.amp.html?cq_ck=1519635854795). The AMP atomics borrow ideas from the normal atomics in order to be brand compliant, yet the implementation is completely separate. Due to the performance constraints of AMP, the AMP atomics are more basic, optimized for mobile and speed. Most of the AMP atomics should be self explanatory, yet the following section briefly describes the main elements. 


### Typography

For AMP pages, we use Google's Roboto font, which is optimized for mobile reading. The atomics offer a limited amount of heading styles: Normal, Bold, XBold, in 3 heading sizes, for both primary and secondary colored text. Paragraph text can be styled in 5 different sizes: xs, s, default, l, xl. Finally, the typography module offers standardized link renditions.

### Color

#### Text colors

The AMP atomics offer only a primary and secondary text color by default. It's possible to add additional colors via custom CSS, yet only do this when there is a strong need, and ensure that the color you add is brand-compliant.

#### Background colors

For each main brand color, the AMP atomics offer 5 shades. You are encouraged to reuse from this color palette. Colors are named on a 5 level scale. Example:

```
.bg--pr-vl{background:#dbcfe9}
.bg--pr-l{background:#b390bb}
.bg--pr-b{background:#7d0063}
.bg--pr-d{background:#631d76}
.bg--pr-vd{background:#42145f}
```
The above example shows the color tones for purple: very light, light, base, dark, very dark. All colors in the atomics are exposed as CSS variables. This allows you to reuse and refer to them as follow:

```
.selector { 
background-color: var(bg--pr-vd);
}
```

A CSS preprocessor is therefore no longer needed to handle color variables. 

#### Gradients

Unlike background colors, gradients are theme-specific. The atomics offer 5 gradient types that apply to the current theme:

- hc: High Contrast
- lcb: Low Contrast, Bright
- lcu: Low Contrast, Ultra Bright
- llc: Light, Low Contrast
- dlw: Dark, Low Contrast


### Grid

The Grid Module is a flexbox-driven layout helper to divide a row into cells, in order to align content. AMP Grid atomic has these features:

- Based on 6 units instead of 12, given limited space on mobile
- Horizontal or vertical gutters, or both
- Equal height behavior by default
- Explicit and responsive cell sizing

More advanced grid features such as push/pull and offsets are currently not supported. Example of a grid with responsively sized grid cell:

```
<div class="grid grid--gutters">
     <div class="grid__item w--11@xs w--12@s w--13@m w--14@l">
         <div class="grid__item-cell bg--vl">Responsive Cell</div>
      </div>
  </div>
```
Note the BEMIT syntax that indicates a size@breakpoint. Although AMP is optimized for mobile, our breakpoint values are the same as those used in the non-AMP UI framework.

### Spacing

The AMP atomics come with a flexible and powerful spacing system that you are strongly encouraged to reuse, in order to avoid custom pixel pushing in each component (which adds to our limited CSS budget). The spacing system consists of a scale of 6 distances:

- 0‎
- a (8px)‎
- b (14px)‎
- c (20px)‎
- d (34px)‎
- e (54px)‎

These can be used in all directions, or for one individual direction, both for padding and margin. Example:

`.pad--t-d`

When you add the above class to an element, it will add a top padding of 34px.  

### Tables

A simple atomic for show tabular data side by side, available in normal and inverted mode.

### Icons

Icons are provided using the Philips icon font, similar to the general UI framework. However, the approach is opposite. Where the non-AMP framework atomics ship with every possible icon that can be used, AMP icons take a bottom-up approach: only define in CSS the actual icons needed. This is needed to stay within the AMP CSS budget, which is only 50KB.

The AMP atomics offer a few options for manipulating icons:

- Primary and secondary colors
- Inverted mode, both primary and secondary colors
- 3 sizes
- Alignment of icon with surrounding text

### Buttons

Similar to the non-AMP atomics, the AMP atomics offer a set of brand-compliant buttons options:

- Types: primary, secondary, conversion
- Styles: filled, outline, both fully opaque and partial opaque
- 3 sizes
- Support for icons within buttons

### Images
The AMP standard itself mandates the use of [amp-img](https://www.ampproject.org/docs/reference/components/amp-img) (instead of img) for every image used on an AMP page. Our Philips atomics therefore offers no additional image facilities, instead the AMP atomics demo page simply shows how to use the standard amp-img component.

### Video

Videos are only supported via standardized amp-components such as amp-youtube. Again, the Philips atomics demo page merely shows how to use the amp component.

## Custom components

This section explains standards and guidelines related to custom coding AMP pages and components. These standards are a supplement to the AMP standards enforced by AMP itself.

### Approach

The general approach when custom coding AMP pags and components is to maximize the reuse of the AMP atomics. Key reason for this is not only consistency, it is above all needed to stay within the tight limitations of the AMP standard, for example the 50KB total CSS size limit. Therefore, study the AMP atomics in detail, and be fully aware of the reusable functionality it delivers.

The mindset of maximum reuse and avoiding complexity should not be restricted to the technical implementation alone. For example, when asked to develop complicated components that put us at risk of breaching hard limits, push back and suggest a simplified design. 

### HTML

AMP has few guidelines regarding the use of markup (HTML), other than the standard page boilerplate and the mandatory use of amp-img instead of img. Markup on AMP pages typically consists of these types:

- boilerplate markup (head, body, standard dependencies)
- amp-component markup (most functionality in AMP is achieved using a component from their [catalog](https://www.ampproject.org/docs/reference/components), each having specific markup requirements)
- free-format markup (any markup you produce outside of amp-components, for example for layout containers)

Free-format markup (which can occur both within amp-components and outside of it) are subject to the normal HTML5 coding guidelines that apply to our non-AMP pages. A summary of the most important guidelines:

- Produce semantic markup, meaning, pick the correct HTML element for each goal. 
- Produce SEO-friendly markup (include alt tags on images, respect the heading levels, etc)
- Avoid bloated markup that has lots of nesting
- Produce syntactically correct markup 

### CSS

Within AMP, CSS is handled differently compared to normal web pages. There is a tight limit of a maximum of 50KB in CSS size. All of this CSS is printed inline in the head section of the page. Our strategy for custom CSS is therefore significantly different from our non-AMP pages:

- We do not use LESS, we hand-write CSS directly to keep a tight control on output size
- We emphasize reuse of atomics to stay within the CSS limit of AMP
- We target [different browsers](https://github.com/tclaeys/philips-fe-standards/wiki/Device-and-browser-support). Given AMP's mobile focus, we do not need to support older browsers (such as IE), and can therefore use more modern, progressive techniques
- We use a different class naming scheme ([BEM](http://getbem.com/introduction/)) to optimize for a smaller CSS output sized

The use of BEM is the biggest change in CSS coding standards. If you are unfamiliar with BEM, please study the [introduction guide](http://getbem.com/introduction/). Below is an example of usage where a non-BEM and a BEM approach are compared.

**_Non-BEM markup_**

```
<nav class="p-menu">\
   <ul class="p-menu-content>
      <li class="p-menu-item">Menu item 1</li>
      <li class="p-menu-item">Menu item 2</li>
      <li class="p-menu-item p-active">Menu item 3</li>
   </ul>
</nav>
```
To style the above markup, we'd normally use nested LESS:

```
.p-menu {
/* menu styles */
   .p-menu-content {
      /* menu content styles */
       .p-menu-item {
          /* menu item styles */
          .p-active {
             /* active menu item styles */
          }
       }
    }
}
```

...Which will compile into this CSS:

```
.p-menu { ... }
.p-menu .p-menu-content { ... }
.p-menu .p-menu-content .p-menu-item { ... }
.p-menu .p-menu-content .p-menu-item .p-active { ... }
```

Note how the length of the selector increases for each nesting level. Given the tight CSS limit of AMP, the above approach will not work for CSS. Another problem  with the approach shown above is CSS specificity. For example, to override the .p-menu-item styles, we would need at least 3, more likely 4 levels of nesting. 

Let's implement the same example using BEM:

**BEM markup**

```
<nav class="menu">\
   <ul class="menu__content>
      <li class="menu__item">Menu item 1</li>
      <li class="menu__item">Menu item 2</li>
      <li class="menu__item menu__item--active">Menu item 3</li>
   </ul>
</nav>
```
In AMP, we will not use LESS. Instead, we benefit from the BEM selector syntax to hand-write this CSS:

```
.menu { ... }
.menu__content { ... }
.menu__item { ... }
.menu__item--active { ... }
```
Note how this CSS is dramatically shorter. No matter the nesting of the markup, each selector has a length of 1.  Furthermore, we removed the p- prefix normally used in our CSS to make for even shorter CSS output. Besides a smaller output, the above styling approach also makes it easier to override styles. 

### JS

No specific JS coding guidelines apply to AMP, since custom JS is not allowed.

### XHR

AMP does not allow for custom JS, yet several amp-components internally make use of XHR requests. As AMP pages are typically experienced from the Google domain, not our first domain, make sure to correctly set cache and CORS headers at the endpoints. 

### Browser support

Although AMP can technically be used to serve desktop or tablet users, we primarily focus on serving smaller devices: smartphones. As such, our browser support standards differ from our normal list. General approach for AMP is to test the last 2 versions of each major mobile browser:

- Mobile Safari, last 2 iOS versions (mandatory)
- Google Chrome on Android (mandatory)
- Firefox on Android (recommended)

## Validation

AMP pages need to be valid, meaning, they need to comply with the AMP standards as dictated by the AMP framework. Validation is all-or-nothing: a single error will render the entire page as invalid, and exclude it from indexing. Given the importance of AMP page validation, we employ the following tactics:

- Server-side, as part of the build process, a subset of AMP pages is automatically tested for validation.
- Client-side, developers should always develop by adding the parameter #development=1 to their URL, whilst opening the devtools console to check for validation errors.
## Summary

Key takeaway points regarding developing AMP pages and components:

- Know the AMP framework, its features and limitations 
- Know the AMP atomics by heart and reuse them as much as possible
- Think mobile-first. Consider the simplest and lightest solution, fight bloat and complexity
- Write CSS to strongly optimize for the smallest output possible















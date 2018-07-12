﻿﻿﻿﻿﻿﻿﻿﻿# ﻿AMP Standards & Coding Guidelines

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

###Images
The AMP standard itself mandates the use of [amp-img](https://www.ampproject.org/docs/reference/components/amp-img) (instead of img) for every image used on an AMP page. Our Philips atomics therefore offers no additional image facilities, instead the AMP atomics demo page simply shows how to use the standard amp-img component.

###Video

Videos are only supported via standardized amp-components such as amp-youtube. Again, the Philips atomics demo page merely shows how to use the amp component.

## Custom components

### HTML
### CSS
### JS

## Validation
## Analytics













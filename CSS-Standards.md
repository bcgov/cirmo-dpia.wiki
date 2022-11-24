# Technologies & Modern Features
* [Bootstrap 5](https://getbootstrap.com/docs/5.2/getting-started/introduction/)
* [SCSS](https://sass-lang.com/documentation/syntax)
* [CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

# Style Guide / Branding
[Figma Style Guide](https://www.figma.com/file/fOpgpUVOEwp0CK48m7f8qB/Wireframes?node-id=42%3A458&t=0Ni1uxckRS9FI3BL-0)

# Naming Conventions
Look for the _Two Dashes style_ under the _Alternative naming schemes_ heading in the following documentation:

[BEM Naming Documentation](https://en.bem.info/methodology/naming-convention/)

# Using CSS Custom Properties with SCSS
This project utilizes element-local CSS custom property definitions wherein a `.bcgovbtn` class may declare its color to be as such: `color: --btn-clr` and then any extensions of this base class may define the value of `--btn-clr` like this: `--btn-clr: #{$text-light}`.

## Example
```
.btn {
  background-color: $primary-color;
  font-family: 'BCSans', sans-serif;
  color: var(--btn-clr); <-- this is where the magic begins
}

.btn__primary {
  --btn-clr: #{$text-light}; <-- note the #{} syntax wrapping the SCSS variable, this is required
}
```  

# TL;DR

When naming new CSS variables use the following convention:

`block-name__elem-name--mod-name--mod-val`

e.g.:

`.btn__primary--type--outline`
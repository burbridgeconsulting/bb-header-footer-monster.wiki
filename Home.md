# Beaver Builder Header/Footer Monster

A simple way of using Beaver Builder for headers and footers.

Thanks to [Dan Frybort](https://www.facebook.com/danfrybort) for the initial summary.

## Problem Summary

### ISSUE

1. We want more flexibility to be able to design more unique custom headers and footers using BB modules and rows
2. We want to set these globally (without having to dig into code) so they appear automatically when creating new pages and posts
3. We want to know that these headers and footers will feature the correct header / footer HTML markup as Russell describes. 
4. We want the flexibility to override this global template on a page by page basis

### SOLUTION

1. BB keeps a global library of rows and modules
2. In the customizer, we would be able to select a custom header and footer, selecting particular rows/modules to make up the new global page template
3. BB would make sure that these global items would integrate into the proper HTML templates with correct markup
3. On a page by page basis we would be able to override the global template header/footer with another global element

### ADVANCED SOLUTION

Ability to set and build not just a general page template from the customizer but other templates such as landing page, blog, shop etc

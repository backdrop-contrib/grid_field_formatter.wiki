## Welcome to the grid_field_formatter wiki!

As an attempt to provide a solution to the question: How do I format a multi value field as a grid?

The Grid Field Formatter module provides a simple way to override the display of multi-value fields to show as a grid/table with a specified number of columns. This module has no pretention of implementing any field: it is not a Table field, such as TableField, or CCK Table Field.
It's just a formatter (display) to render multi-value fields with a grid/table layout instead of a list of items.

### Examples

A simple setup or application of this module would be to build a simple image gallery, with thumbnails, opening in a lightbox and displayed in a grid/table layout with 5 columns:
- Add a Content Type Photo Album, for example, with a multi-value Image field. 
- Make sure Grid Field Formatter is enabled for the Image field type. 
- Then, configure the display formatter of the image field in the Photo Album to display in a lightbox, with its multi-value thumbnails in a grid layout with 5 columns.

Another example would be to display in a table layout with 4 columns, "Related Products" provided by a multi-value Product Reference or Entity Reference field. By enabling grid field formatter for these fields for the given view mode, the values (for example, products with an add to cart form) would display in a table/grid layout.

![Display of multi-value image and product reference fields](https://www.drupal.org/files/project-images/20130224GFF_front-end-result-v2.jpg)

## Installation and configuration:
![grid_field_formatter installation 1](https://www.drupal.org/files/project-images/201302252104GFF_back-end-config-v3.jpg)



Contributions are welcome!!
Feel free to follow up in the issue queue for any contributions, bug reports, feature requests.
Tests, feedback or comments in general are highly appreciated.

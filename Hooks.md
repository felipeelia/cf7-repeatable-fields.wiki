The available filters are:

## wpcf7_field_group_add_button_atts

Filters the add button attributes.

Parameters:
 * `$attributes`: Array of attributes for the add button. Keys:
	 * `group_id`: group ID
	 * `additional_classes`: css class(es) to add to the button
	 * `text`: text used for the button

Return value: array of button attributes

Example
```php
// In your theme's functions.php
function customize_add_button_atts( $attributes ) {
	return array_merge( $attributes, [ 'text' => 'Add Entry' ] );
}
add_filter( 'wpcf7_field_group_add_button_atts', 'customize_add_button_atts' );
```

## wpcf7_field_group_add_button ###

Filters the add button HTML.

Parameters:
* `$html`: Default add button HTML
* `$group_id`: The group ID

Return value: button HTML

## wpcf7_field_group_remove_button_atts ###

Filters the remove button attributes.

Parameters:
 * `$attributes`: Array of attributes for the remove button. Keys:
	 * `group_id`: group ID
	 * `additional_classes`: css class(es) to add to the button
	 * `text`: text used for the button

Return value: array of button attributes

## wpcf7_field_group_remove_button ###

Filters the remove button HTML.

Parameters:
* `$html`: Default remove button HTML
* `$group_id`: The group ID

Return value: button HTML

## wpcf7_field_group_max_rows

Since: 3.0.0

Filters the maximum number of submitted rows accepted for a group on the server. The default is 50 and the minimum is 1. This does not limit the frontend add button; rows above the configured maximum are excluded from repeated-group validation and mail expansion.

Parameters:
* `$max_rows` (int): Maximum accepted row count. Default 50.
* `$group_id` (string): The current group ID.

Return value: integer maximum row count.

Example: accept up to 100 rows for the `emails` group and keep the default for other groups.

```php
add_filter( 'wpcf7_field_group_max_rows', function ( $max_rows, $group_id ) {
    return 'emails' === $group_id ? 100 : $max_rows;
}, 10, 2 );
```

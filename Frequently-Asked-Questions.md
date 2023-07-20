You can add that JS through your theme OR use some plugin like [Simple Custom CSS and JS](https://wordpress.org/plugins/custom-css-js/).

<details><summary><h2>Can I change the add/remove buttons?</h2></summary>

Yes. You can use `wpcf7_field_group_add_button_atts`, `wpcf7_field_group_add_button`, `wpcf7_field_group_remove_button_atts`, and `wpcf7_field_group_remove_button` filters, as shown above. Props to @berniegp.

</details><details><summary><h2>How can I display the group index number in the form?</h2></summary>

You'll have to use the `wpcf7-field-groups/change` jQuery event.

In the Form tab, add an element to hold the group index. In this example, it'll be a `<span>` with the `group-index` class:
```html
[field_group emails id="emails-groups" tabindex:1]
	<p>Group #<span class="group-index"></span></p>
	<label>Your Email (required)[email* your-email]</label>
	[radio your-radio use_label_element default:1 "radio 1" "radio 2" "radio 3"]
	[select* your-menu include_blank "option1" "option 2"]
	[checkbox* your-checkbox "check 1" "check 2"]
[/field_group]
```

And then you’ll have to add this to your JavaScript code:
```js
jQuery(function($) {
	$('.wpcf7-field-groups').on('wpcf7-field-groups/change', function() {
		var $groups = $(this).find('.group-index');
		$groups.each(function() {
			$(this).text($groups.index(this) + 1);
		} );
	}).trigger('wpcf7-field-groups/change');
});
```
</details>
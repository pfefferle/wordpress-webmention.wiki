
## class-avatar-store.php

- [`sideload_webmention_avatar`](sideload_webmention_avatar) Fires on a successful creation of a sideloaded avatar in the store
- [`webmention_avatar_directory`](webmention_avatar_directory)

## class-comment-type.php

- [`register_webmention_comment_type_args`](register_webmention_comment_type_args) Filters the arguments for registering a comment type.

## class-comment-walker.php

- [`webmention_cite`](webmention_cite)
- [`webmention_comment_metadata`](webmention_comment_metadata)
- [`webmention_reaction_overlay`](webmention_reaction_overlay)

## class-comment.php

- [`webmention_comment_template`](webmention_comment_template)

## class-item.php

- [`webmention_item_commentdata_array`](webmention_item_commentdata_array)

## class-jsonld.php

- [`webmention_handler_jsonld_set_properties`](webmention_handler_jsonld_set_properties)

## class-meta.php

- [`webmention_handler_meta_set_properties`](webmention_handler_meta_set_properties)

## class-mf2.php

- [`webmention_handler_mf2_set_properties`](webmention_handler_mf2_set_properties)
- [`webmention_mf2_class_mapper`](webmention_mf2_class_mapper)
- [`webmention_mf2_rel_mapper`](webmention_mf2_rel_mapper)

## class-receiver.php

- [`edit_webmention`](edit_webmention) Fires after a webmention is updated in the database.
- [`webmention_comment_data`](webmention_comment_data) Filter Comment Data for Webmentions.
- [`webmention_data_error`](webmention_data_error) Fires if Error is Returned from Filter.
- [`webmention_endpoint_form`](webmention_endpoint_form)
- [`webmention_post`](webmention_post) Fires when a webmention is created.
- [`webmention_schedule_message`](webmention_schedule_message)
- [`webmention_success_message`](webmention_success_message) Filters the message that is returned when a Webmention was received successfully.
- [`webmention_supported_delete_codes`](webmention_supported_delete_codes)
- [`webmention_target_updated_notification`](webmention_target_updated_notification) Fires if the received webmention is not a response but just an update notification.
- [`webmention_unknown_type`](webmention_unknown_type) Fires if an Unregistered Comment Type is About to Be Added
- [`webmention_update_message`](webmention_update_message) Filters the message that is returned when a Webmention already exists and was updated.

## class-request.php

- [`webmention_request_get_args`](webmention_request_get_args)

## class-response.php

- [`webmention_http_error_codes`](webmention_http_error_codes) Filter the mapping of HTTP status codes to Webmention error codes.

## class-sender.php

- [`http_headers_useragent`](http_headers_useragent)
- [`send_webmention`](send_webmention)
- [`webmention_links`](webmention_links)
- [`webmention_post_send`](webmention_post_send)
- [`webmention_send_vars`](webmention_send_vars)
- [`webmention_server_url`](webmention_server_url)

## class-upgrade.php

- [`webmention_migrate`](webmention_migrate) Fires when the system has to be migrated.

## comment-form.php

- [`webmention_comment_form_template_after`](webmention_comment_form_template_after) Hook to add custom content after the Webmention form added to the comment form.
- [`webmention_comment_form_template_before`](webmention_comment_form_template_before) Hook to add custom content before the Webmention form added to the comment form.
- [`webmention_form_submit_text`](webmention_form_submit_text)

## comment.php

- [`before`](before)

## comments.php

- [`webmention_after_reaction_list`](webmention_after_reaction_list)
- [`webmention_before_reaction_list`](webmention_before_reaction_list)

## endpoint-form.php

- [`webmention_endpoint_form_after_input_fields`](webmention_endpoint_form_after_input_fields)
- [`webmention_endpoint_form_before_form`](webmention_endpoint_form_before_form)
- [`webmention_endpoint_form_before_input_fields`](webmention_endpoint_form_before_input_fields)

## functions.php

- [`get_avatar_comment_types`](get_avatar_comment_types) Filters the list of allowed comment types for retrieving avatars.
- [`registered_webmention_comment_type`](registered_webmention_comment_type) Fires after a Webmention comment type is registered.
- [`separate_webmentions_from_comments`](separate_webmentions_from_comments)
- [`webmention_comment_form`](webmention_comment_form) Filter the template used to render the Webmention form.
- [`webmention_comment_string`](webmention_comment_string) Filters the returned comment type string.
- [`webmention_comment_type`](webmention_comment_type)
- [`webmention_endpoint`](webmention_endpoint)
- [`webmention_form_text`](webmention_form_text)
- [`webmention_nomention_class`](webmention_nomention_class) Filters the CSS class name used to prevent sending Webmentions for a link.
- [`webmention_post_id`](webmention_post_id)
- [`webmention_process_type`](webmention_process_type)
- [`webmention_refresh`](webmention_refresh)
- [`webmention_site_supports_blocks`](webmention_site_supports_blocks) Allow plugins to disable block editor support,
- [`webmention_use_block_hooks`](webmention_use_block_hooks) Filter whether the Webmention form block is added through Block Hooks.
- [`webmentions_open`](webmentions_open) Filters whether the current post is open for webmentions.

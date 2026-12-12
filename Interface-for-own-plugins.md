# Interface for own plugins

A plugin can describe its settings through the filter `lighthouse_connector_settings`. Lighthouse shows them per site in the **Settings** tab: on the left the plugins under the name WordPress lists, on the right tabs, sections and fields. The site has to have granted the permission **Settings**. The interface carries a version number of its own (currently 2.5; 2.4 from connector 0.37, 2.3 from connector 0.31, 2.2 from connector 0.21, 2.0 from connector 0.11), independent of Lighthouse.

```php
add_filter( 'lighthouse_connector_settings', function ( $providers ) {
	$providers['my-plugin'] = array(
		'plugin'   => 'my-plugin/my-plugin.php',
		'tabs'     => array( 'general' => 'General', 'mail' => 'E-mail' ),
		'sections' => array(
			'basics'  => array( 'label' => 'Basics', 'tab' => 'general' ),
			'sending' => array( 'label' => 'Sending', 'tab' => 'mail', 'description' => 'Sender and recipients.' ),
		),
		'fields'   => array(
			array( 'key' => 'limit', 'label' => 'Limit', 'type' => 'number', 'section' => 'basics', 'min' => 1, 'max' => 500, 'unit' => 'entries' ),
			array( 'key' => 'mode', 'label' => 'Mode', 'type' => 'select', 'section' => 'basics', 'options' => array( 'a' => 'A', 'b' => 'B' ) ),
			array( 'key' => 'note', 'label' => 'Note', 'type' => 'text', 'section' => 'basics', 'show_if' => array( 'field' => 'mode', 'is' => 'b' ) ),
			array( 'key' => 'token', 'label' => 'Token', 'type' => 'secret', 'section' => 'basics' ),
			array( 'key' => 'sender', 'label' => 'Sender', 'type' => 'email', 'section' => 'sending' ),
		),
		'get'      => function () {
			return get_option( 'my_plugin', array() );
		},
		'set'      => function ( $values ) {
			update_option( 'my_plugin', array_merge( get_option( 'my_plugin', array() ), $values ) );
			return true;
		},
	);
	return $providers;
} );
```

- Field types: `text`, `textarea`, `code`, `number`, `bool`, `select`, `radio`, `multiselect`, `checkboxes`, `list`, `email`, `url`, `color`, `date`, `time`, `secret`, `info`, from 2.2 `rows`, from 2.3 `action`. `options` may also be a function that supplies the choices only when asked. Lighthouse shows `bool` as a switch, `multiselect` as a search field with the chosen entries, and `checkboxes` up to twelve options as boxes, above that as a search field as well.
- Further details per field: `help`, `placeholder`, `unit`, `min`, `max`, `step`, `maxlength`, `rows`, `required`, `readonly`, `width`, `show_if`. `tabs` and `sections` are optional; without them the text in `section` is the heading.
- `set` receives only the changed values, already checked for type, choices and limits, and can refuse with a `WP_Error`.
- Values of `secret` fields never leave the site; they can only be replaced.
- If something was changed on the site between loading and saving, the connector refuses to save.
- The interface has no address of its own. `get` and `set` run only inside a verified, signed command of the paired Lighthouse instance; every other call is refused. A plugin needs no REST or AJAX endpoint for this and should not create one; no check for the signed-in user belongs in `get` and `set`, because there is none at that moment.
- Unknown details are passed over, an unknown field type counts as `text`. Older descriptions keep working unchanged.
- **From 2.2:** field type `rows` (a table with fixed columns of the types `text`, `number`, `bool`, `select`, `email`, `url`; `sortable`, `min_rows`, `max_rows`, `unique`, `add_label`, `show_if` per column with `is` or `tag`). Choices may carry `hint`, `tag`, `tag_style`, `depth`, `group`, `title` and `state` (`ok`, `name_only`, `orphaned`); the search runs over all words in name and hint. With `options_load => 'lazy'` Lighthouse loads the choices only when the list opens (with `search => 'server'` anew for every search); the function `describe` at the provider supplies the names of stored values and serves the check before `set`. The filter gets the version as its second argument (`add_filter( …, 10, 2 )`), and there is the constant `LIGHTHOUSE_CONNECTOR_SETTINGS_API`. Lighthouse tells the connector up to which version it can display; the connector uses the lower one. A plugin describes `rows` and choices loaded on demand only from 2.2 on and supplies a substitute otherwise. Loading on demand is not logged, and the results stay in the open form only.
- **From 2.2, read-only:** Lighthouse shows a `rows` field with `readonly` as a table without editing, adding, moving and deleting; it is never sent along when saving, and the connector refuses it if it is.
- **From 2.3:** field type `action`, a button that runs a function of the plugin without saving: `'run' => function () { … }` returns a message (text or `array( 'ok' => true, 'message' => … )`), `false` or a `WP_Error` as a failure. Plus `button` (label, otherwise `label`), `confirm` (text of a confirmation before running) and `danger` (red button). Lighthouse shows the message below the button, reads the form anew afterwards unless something is unsaved, and logs field and result. An action field has no value, does not count for the conflict check and does not appear for several sites at once. Older Lighthouse versions do not get to see it at all.
- **From 2.4:** entry `privacy` at the provider: a function that returns the privacy report of the plugin in the structure `privacy-report/1` (see “Privacy (all sites)”). The connector hands out the reports of all plugins through the command `settings.privacy` (permission **Settings**); for requests from 2.4 on a plugin no longer describes its privacy tab as a settings tab.
- **From 2.4, notices at a field:** a field can carry `notice` (a note or warning of the plugin about the stored value; it stands below the field until the field is changed). A colour field can name with `contrast` the colour it has to stand out from, with a minimum contrast (4.5:1 after WCAG by default); Lighthouse computes along while typing and in the colour picker and names a contrast that is too weak. Both are hints; saving stays possible.
- **From 2.5, files in actions:** an action can take a file (`'upload' => array( 'extensions' => array( 'json' ), 'max_bytes' => … )`; `run` gets `name`, `content`, `size`) and hand one out (`'download' => true`, in the result `'file' => array( 'name' => …, 'content' => … )`), for import and export of the settings, for example. Allowed in both directions are only the data formats `json`, `xml`, `csv`, `txt`, `yml`, `yaml`, `ini`, `zip` up to 2 MB. Lighthouse passes the file on and saves it at the user as a download; it is never shown or stored, and the audit log only says that it went or came. Such actions are not offered to sites in polling mode.
- For several sites, a change to a rows field whose lists differ replaces the whole list on every site; the confirmation points that out. Choices loaded on demand are searched on the first site, and every site checks its values itself when saving.

**Several sites at once:** tick sites in the list of sites and choose **Plugin settings**. Offered are the plugins that provide settings on at least two of the chosen sites, with the fields present everywhere there. If the values differ, the field stays empty and names the values per site; only what was changed is saved, everything else stays per site as it is. Every site is read on its own; saving runs as a job in the background, and the result stands per site in the job. The values stay in the memory of Lighthouse only and do not end up in the database. For the WP Lighthouse Connector the **permissions** of this instance come first (system administrator, own sites): ticked is what all chosen sites allow; a newly set tick is added on all sites, a removed one goes everywhere, all other permissions stay per site as they are.

---

← [Retention and privacy](Retention-and-privacy) · [Contents](Home) · [Development and limits](Development-and-limits) →

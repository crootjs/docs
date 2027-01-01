# `combobox.js` Module Documentation

*[Bahasa Indonesia](../combobox)*

`combobox.js` (since 0.0.44) turns a plain `<select>` into a list you can search by typing: cities, study programs, or employees, when there are too many to scroll. It replaces Select2 and Choices, without jQuery or any dependency.

The original `<select>` stays in the form and keeps the value. Submitting, `serializeForm`, `form.js` and `onChange` work as usual, and without JavaScript the page still has that `<select>`.

For short lists (up to about ten options) a plain `<select>` is quicker to use, especially on phones.

## Example

```html
<label for="city">City</label>
<select id="city" name="city" required>
  <option value="">Choose a city</option>
  <option value="3273">Kota Bandung</option>
  <option value="3205">Kabupaten Garut</option>
</select>
<script type="module" src="index.js"></script>
```

```javascript
// index.js
import { initCombobox } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/combobox.js";

initCombobox("city");
```

Search ignores case and accents and matches all words in any order: "band kab" finds "Kabupaten Bandung".

## `initCombobox(id, options)`

`id` is the ID of the `<select>`. Returns `{ input, open(), close(), refresh(), remove() }`, or `null` (with a console warning) when the `<select>` doesn't exist.

| Option | Default | Description |
|---|---|---|
| `source` | – | Async function for options from a server, see below |
| `minLength` | `1` | Number of letters before `source` is called; `0` = as soon as it opens |
| `delay` | `250` | Milliseconds to wait for typing to stop before searching |
| `limit` | `100` | Number of options drawn at once; the rest is reached by typing |
| `placeholder` | text of `<option value="">` | Placeholder of the box |
| `texts` | – | Replacements for the built-in Indonesian texts, see below |

Taken from the HTML:

- `<option value="">` means "nothing chosen": it is left out of the list and its text becomes the placeholder. When the `<select>` isn't `required`, there is a × button to clear the choice.
- `multiple` gives a multiple choice (below).
- `<optgroup>`, `<option disabled>`, `disabled`, `required` and `<label for>` all apply.

What it returns:

- `refresh()`: call it after changing `select.value` from code (browsers don't report such changes). Added or removed `<option>`s, `disabled`, and `form.reset()` are picked up automatically.
- `open()`, `close()`: open (and focus) and close the list.
- `remove()`: puts the `<select>` back as it was.
- `input`: the text box element.

Every choice the user makes fires `input` and `change` on the `<select>`:

```javascript
import { onChange } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";

onChange("city", select => console.log(select.value));
```

## Multiple Choice

```html
<label for="topics">Topics</label>
<select id="topics" name="topics" multiple>
  <option>Mathematics</option>
  <option>Statistics</option>
</select>
```

Chosen items appear above the box, each with a remove button. The list stays open so several can be picked in a row; Backspace in an empty box removes the last one.

## Options from a Server

`source(query, { signal })` returns an array of `{ value, label, group, disabled }` (the last two optional), or `null` on failure. `signal` is aborted as soon as the user types again; pass it to `getJSON` so old requests don't load the server. Old answers that arrive late are always dropped.

```javascript
import { getJSON } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/api.js";
import { initCombobox } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/combobox.js";

initCombobox("employee", {
    minLength: 2,
    source: async (query, { signal }) => {
        const { status, data } = await getJSON(`https://api.example.com/employees?search=${encodeURIComponent(query)}`, null, { signal });
        return status === 200 ? data.map(person => ({ value: person.id, label: person.name })) : null;
    }
});
```

The chosen item is added to the `<select>` as an `<option>`, so it is submitted with the form. For an initial value (an edit page), write `<option value="..." selected>` in the HTML.

## Keyboard and Screen Readers

Follows the ARIA 1.2 combobox pattern.

| Key | Action |
|---|---|
| ↓ / ↑ | Opens the list, then moves through it (wraps, skips `disabled`) |
| Alt+↓ / Alt+↑ | Opens / closes without moving |
| PageDown / PageUp | Moves ten options |
| Enter | Chooses. Doesn't submit the form while the list is open |
| Esc | Closes only the list, not a surrounding `<dialog>` |
| Tab | Goes to the next field; text that wasn't chosen is discarded |

The number of results is announced once typing stops. The box takes its name from the `<select>`'s `<label>`.

## With `form.js`

Nothing to set up: the error message shows under the box, focus moves to the box, and the message disappears after a choice.

## Texts and Appearance

`texts` replaces some or all of the built-in texts:

```javascript
initCombobox("city", {
    texts: {
        placeholder: "Type to search",
        empty: "No matches.",
        loading: "Searching…",
        error: "Could not load options.",
        minLength: n => `Type at least ${n} letters.`,
        more: (shown, total) => `Showing ${shown} of ${total}. Type to narrow down.`,
        count: n => `${n} options.`,
        clear: "Clear selection",
        remove: label => `Remove ${label}`,
        selected: "Selected"
    }
});
```

Colors follow the croot.css variables. Classes you can override: `.crootjs-combobox`, `.crootjs-combobox-list`, `.crootjs-combobox-option`, `.crootjs-combobox-active`, `.crootjs-combobox-chips`. On sites with a strict CSP, load `min/combobox.css` as described in [Content-Security-Policy](./#sites-with-a-strict-content-security-policy).

The list is drawn in the top layer (`popover`), so containers with `overflow` and `<dialog>` don't clip it, and it moves above the box when there is little room below.

## Notes

- Adding new options that aren't in the list (tagging) isn't supported yet.
- Example: [croot.js.org/examples/element/combobox/](https://croot.js.org/examples/element/combobox/).

# Skill: 4me UI Extension Developer

---
name: 4me-ui-extensions
description: Knowledge base and syntax guide for developing 4me (formerly ITRP / R-Service / Xurrent) UI Extensions, including Custom HTML/CSS layout patterns, jQuery/ITRP JavaScript API interactions, form field manipulation, metadata access, dynamic visibility, and event hooks.
---

# 4me UI Extensions (Xurrent / ITRP) Guide

This skill provides comprehensive documentation and patterns for building UI Extensions in 4me.

---

## 1. Core Architecture & Runtime Scope

UI Extensions run inside the 4me web application sandbox. Each UI Extension consists of:
- **HTML**: Standard markup rendered within an isolated container.
- **CSS**: Scoped styling for layout and presentation.
- **JavaScript**: Client-side logic executed with access to the global `ITRP` object and jQuery context.

### Essential Initialization Pattern
Every UI Extension JavaScript code MUST start with the following boilerplate:
```javascript
var $ = ITRP.$;            // Embedded jQuery instance
var $extension = $(this);  // Container scope for this specific UI Extension
```

---

## 2. Global `ITRP` JavaScript API Reference

### Core Properties
- `ITRP.$`: Access to the jQuery library used by 4me.
- `ITRP.context`: Identifies the active view environment.
  - `'self_service'`: Self Service portal view.
  - `'full_ui'`: Specialist / Full UI view.
- `ITRP.record.new`: `true` if creating a new record, `false` if editing an existing record.
- `ITRP.record.initialValues.get('field_name', 'attribute')`: Accesses initial values before form edit.
  - Example: `ITRP.record.initialValues.get('status')`
  - Reference Example: `ITRP.record.initialValues.get('team', 'name')`

### Hook Registration (`after-prefill`)
Executes logic **after** 4me fills form elements with existing record data:
```javascript
ITRP.hooks.register('after-prefill', function() {
  // Executed after data population step
  var initialVal = $extension.find('#my_field').val();
});
```

### Scope Utility Functions
- `ITRP.hasFormData($container)`: Returns `true` if any form field inside `$container` has a non-empty value.
- `ITRP.clearFormData($container)`: Resets and clears all form fields within `$container`.

---

## 3. Form Field Manipulation Methods (`ITRP.field`)

Use `ITRP.field('field_name')` to query standard form fields across Requests, Tasks, CI, Risks, Problems, etc.

| Method | Description | Usage Example |
| :--- | :--- | :--- |
| `.val([value])` | Get or set field value | `var val = ITRP.field('subject').val();`<br>`ITRP.field('note').val({ html: '<b>Bold</b>' });` |
| `.required([boolean])` | Toggle required status | `ITRP.field('note').required(true);` |
| `.readonly([boolean])` | Set read-only state | `ITRP.field('severity').readonly(true);` |
| `.show()` | Reveal standard field | `ITRP.field('note').show();` |
| `.hide()` | Hide standard field | `ITRP.field('note').hide();` |
| `.toggle(boolean)` | Conditional visibility | `ITRP.field('note').toggle(status === 'assigned');` |
| `.size()` | Count attached files | `var count = ITRP.field('attachment').size();` |
| `.placeholder(str)` | Set Note placeholder text | `ITRP.field('note').placeholder('Describe the issue...');` |
| `.data('item')` | Fetch metadata object | `var si = ITRP.field('service_instance').data('item');` |
| `.on(evt, fn)` | Attach event listener | `ITRP.field('status').on('change', function() { ... });` |
| `.off(evt, fn)` | Remove event listener | `ITRP.field('status').off('change', fn);` |
| `.trigger(evt)` | Dispatch event manually | `ITRP.field('status').trigger('change');` |

---

## 4. UI Extension Custom Fields & Attributes Access

### Suggest Fields (Single & Multiple Selection)
Access selected objects in custom suggest controls (`data-custom-view` or `data-suggest`):

```javascript
// Single-select custom field:
var selectedItem = $extension.find('#color').data('item');
if (selectedItem && selectedItem.reference === 'orange') {
  // Selected item reference matches 'orange'
}

// Multi-select custom field:
var items = $extension.find('#colors').data('items') || [];
var hasOrange = items.some(function(item) { return item.reference === 'orange'; });
```

### Standard Item Attributes Available:
- `item.id`: Unique system record ID.
- `item.display_name`: Display title or aggregated name.
- `item.reference`: Code reference key (primarily Custom Collection elements).
- `item.custom_fields['Field Name']`: Custom metadata attributes configured on the Custom View.

### Populating Suggest Fields Programmatically:
```javascript
// Set by numeric Record ID:
$extension.find('#person_field').val(123456);

// Multi-select by Array of IDs:
$extension.find('#people_field').val([123456, 987654]);

// Set by Custom Collection Reference:
$extension.find('#cost_center').val({ reference: "cost-center-a" });
$extension.find('#cost_centers').val({ reference: ["cost-a", "cost-b"] });
```

---

## 5. UI Layout Standard Structure & CSS Classes

4me UI extension markup standard rules:
- Standard row container: `<div class="row vertical">` or `<div class="row horizontal">`
- Checkbox container: `<div class="row vertical checkbox">`
- Rich Text field: `<div id="field_id" class="rich-text"></div>`
- Date inputs: `<input id="date_id" type="text" class="date">`
- Custom collection suggest: `<div id="suggest_id" data-custom-view="collection_name"></div>`
- Multi-suggest: `<div id="suggest_id" data-multiple data-custom-view="collection_name"></div>`

---

## 6. Common Design Patterns & Recipes

### Recipe A: Conditional Field Visibility
```html
<div class="row vertical">
  <label for="category">Category</label>
  <select id="category" class="required">
    <option value=""></option>
    <option value="pesticide">Pesticide</option>
    <option value="detergent">Detergent</option>
  </select>
</div>

<div class="row vertical">
  <label for="epa">EPA number</label>
  <input id="epa" type="number" class="required">
</div>
```
```javascript
var $ = ITRP.$;
var $extension = $(this);

var $category = $extension.find('#category');
var $epa = $extension.find('#epa');
var $epa_row = $epa.closest('.row');

$category.on('change', function() {
  if ($category.val() === 'pesticide') {
    $epa_row.show();
  } else {
    $epa_row.hide();
    $epa.val('').trigger('change');
  }
}).trigger('change');
```

### Recipe B: Restrict Checkbox Selection Count
```javascript
var $ = ITRP.$;
var $extension = $(this);

var minimum = 1;
var maximum = 2;
var $checkboxes = $extension.find('#section_id :checkbox');

$checkboxes.on('change', function() {
  var $changed = $(this);
  var checkedCount = $checkboxes.filter(':checked').length;

  if ($changed.is(':checked') && checkedCount > maximum) {
    $changed.prop('checked', false);
  }

  $checkboxes.toggleClass('invalid', $checkboxes.filter(':checked').length < minimum);
}).trigger('change');
```

### Recipe C: Dynamic Repeating Field Sets
```javascript
var $ = ITRP.$;
var $extension = $(this);

var $sections = $extension.find('.section');
var $addButton = $extension.find('#add-set');

ITRP.hooks.register('after-prefill', function() {
  $sections.filter('.hidden-section').each(function() {
    var $sec = $(this);
    if (ITRP.hasFormData($sec)) {
      $sec.removeClass('hidden-section');
    }
  });
});

$addButton.on('click', function(e) {
  e.preventDefault();
  var $hidden = $sections.filter('.hidden-section');
  if ($hidden.length === 1) $addButton.hide();
  $hidden.first().removeClass('hidden-section');
});

$extension.find('a.remove-set').on('click', function(e) {
  e.preventDefault();
  var $sec = $(this).closest('.section');
  $sec.addClass('hidden-section');
  ITRP.clearFormData($sec);
  if ($sections.filter('.hidden-section').length > 0) $addButton.show();
});
```

### Recipe D: Accessing View Metadata across Suggest Fields
```javascript
var $ = ITRP.$;
var $extension = $(this);

var $person = $extension.find('#person');
var $manager = $extension.find('#manager');
$manager.readonly(true);

$person.on('change', function() {
  var itemData = $person.data('item');
  var manager = itemData ? itemData.manager : null;

  $manager.val(manager ? manager.id : '');
  $manager.closest('.row').toggleClass('hide', !manager);
});
```

### Recipe E: Restrict Datepicker Inputs
```javascript
var $ = ITRP.$;
var $extension = $(this);

ITRP.hooks.register('after-prefill', function() {
  $extension.find('#start_date')
    .dateEntry('change', { minDate: '-2d', maxDate: '+3w' })
    .datepick('option', { 
      minDate: '-2d', 
      maxDate: '+3w',
      onDate: $.datepick.noWeekends 
    });
});
```

### Recipe F: Context-based Field Hiding (Self Service Creation)
```javascript
var $ = ITRP.$;
var $extension = $(this);

var $targetRow = $extension.find('#phone-number').closest('.row');
var isSelfServiceNew = (ITRP.context === 'self_service') && ITRP.record.new;

$targetRow.toggleClass('hide', isSelfServiceNew);
```

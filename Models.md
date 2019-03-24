## Field types

### auto-field
An int-field that automatically increments according to available IDs. You usually won’t need to use this directly; a primary key field will automatically be added to your model if you don’t specify otherwise.

### big-auto-field
A 64-bit integer, much like an int-field except that it is guaranteed to fit numbers from -9223372036854775808 to 9223372036854775807. 

### boolean-field
A true/false field, a tiny-int field and length 1.

The default form widget for this field is checkbox input.

The default value of boolean-field is None when field :default isn’t defined.

### char-field

A string field, for small- to large-sized strings.

For large amounts of text, use text-field.

The default form widget for this field is a TextInput.

char-field has one extra required argument:

#### :max_length

The maximum length (in characters) of the field.

### date-field
A timestamps field, represented as int-field.

#### :auto_now
Automatically set the field to now every time the data is saved. Useful for “last-modified” timestamps. Note that the current date is always used; it’s not just a default value that you can override.

#### :auto_now_add
Automatically set the field to now when the data is first created. Useful for creation of timestamps. Note that the current date is always used; it’s not just a default value that you can override. So even if you set a value for this field when creating the object, it will be ignored. 

### date-time-field
A date and time, represented as int-field. Takes the same extra arguments as date-field.

### int-field
An integer. Values from -2147483648 to 2147483647 are safe in all databases.

### pos-int-field
An integer. Values from 0 to 4294967295 are safe in all databases.

### big-int-field
An integer. Values from -9223372036854775808 to 9223372036854775807 are safe in all databases.


### tiny-int-field
Like an integer-field, but only allows values under a certain (database-dependent) point.
Values from -128 to 127 are safe in all databases.

### small-int-field
Like an integer-field, but only allows values under a certain (database-dependent) point.
Values from  -32768 to 32767 are safe in all databases.








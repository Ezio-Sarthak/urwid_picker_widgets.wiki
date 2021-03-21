Wraps [`urwid.Columns`](http://urwid.org/reference/widget.html#columns) to make it selectable and adds behavior. The original creator of this library is [AFoeee](https://github.com/AFoeee).

![Demonstration of SelectableRow](images/selectable_row/selectable_row.png)

This class has been slightly modified, but essentially corresponds to [this class posted on stackoverflow](  
https://stackoverflow.com/questions/52106244/how-do-you-combine-multiple-tui-forms-to-write-more-complex-applications#answer-52174629).  


***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Mandatory parameters](#mandatory-parameters)
      2. [Optional parameters](#optional-parameters)
   2. [Methods](#methods)
   3. [Variables](#variables)
      1. [Internal variables](#internal-variables)
2. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
   3. [Other alignment](#other-alignment)
   4. [Update entry on selection](#update-entry-on-selection)


***


# Implementation

## Constructor

### Mandatory parameters

* **_`contents`_**: _list_like_object_  
The elements are translated into [`urwid.Text`](http://urwid.org/reference/widget.html#text) widgets, which form the content of the columns.

### Optional parameters

* **_`align`_**`= "left"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`.

* **_`on_select`_**`= None`: _callable_ / _None_  
A hook which defines the behavior that is executed when **enter** is pressed.

* **_`space_between`_**`= 2`: _int_  
The number of spaces between the columns.


## Methods

* **`set_contents(contents)`** -> _None_  
Replaces the current content with a new one. See constructor parameter `contents`.
  * **`contents`**: _list_like_object_


## Variables

* **_`contents`_**: _list_like_object_  
Holds the displayed values.

* **_`on_select`_**: _callable_ / _None_  
See constructor parameter `on_select`.

### Internal Variables

* **_`_columns`_**: [_urwid.Columns_](http://urwid.org/reference/widget.html#columns)  
The original widget that is wrapped. This is used for updating the content.


***


# Examples

## Template

The following examples focus on the creation of `SelectableRow`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_picker_widgets import SelectableRow        # installed via pip
    import urwid                                              # installed via pip

    # insert example here

    loop = urwid.MainLoop(urwid.Filler(selectable_row, "top"))
    loop.run()

To quit the test program, press **ctrl + c**.

## Minimal
    selectable_row = SelectableRow(["col1", "col2", "col3", "col4"])

![Demonstraion of example 'Minimal'](images/selectable_row/minimal.png)

## Other alignment
    selectable_row = SelectableRow(["col1", "col2", "col3", "col4"], 
                                   align="center")

![Demonstraion of example 'Other alignment'](images/selectable_row/other_alignment.png)

## Update entry on selection
    # Will be executed when 'enter' is pressed.
    def update(row):
        old_contents = row.contents
        new_contents = ["new_{}".format(c) for c in old_contents]
        row.set_contents(new_contents)

    selectable_row = SelectableRow(["col1", "col2", "col3", "col4"],
                                   on_select=update)

![Demonstraion of example 'Update entry on selection'](images/selectable_row/update_entry.png)

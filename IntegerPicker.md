Serves as a selector for integer numbers. 

![Demonstration of IntegerPicker](images/integer_picker/integer_picker.png)

The original creator of this library is [AFoeee](https://github.com/AFoeee).

***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Mandatory parameters](#mandatory-parameters)
      2. [Optional parameters](#optional-parameters)
   2. [Methods](#methods)
      1. [Internal methods](#internal-methods)
   3. [Variables](#variables)
      1. [Internal variables](#internal-variables)
2. [Controls](#controls)
3. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
   3. [Descending Order](#descending-order)
   4. [Change limits](#change-limits)
   5. [Display formatted value](#display-formatted-value)
   6. [Styled](#styled)
   7. [In context with other widgets](#In-context-with-other-widgets)
4. [Design Decisions](#design-decisions)


***

# Implementation

## Constructor

### Mandatory parameters

* **_`value`_**: _int_  
The initial value must be greater than or equal to `min_v` and less than or equal to `max_v`.

### Optional parameters

* **_`min_v`_**`= (-sys.maxsize - 1)`: _int_   
The minimal value must be less than or equal to `max_v`.

* **_`max_v`_**`= sys.maxsize`: _int_   
The maximal value must be greater than or equal to `min_v`.

* **_`step_len`_**`= 1`: _int_  
This specifies the amount by which the current value is reduced or increased when the **up** or **down** key is pressed.

* **_`jump_len`_**`= 100`: _int_  
This specifies the amount by which the current value is reduced or increased when **page up/down** or **mouse wheel up/down** is inputted.

* **_`on_selection_change`_**`= None`: _callable_ / _None_  
A hook which is triggered when the current values changes.

* **_`initialization_is_selection_change`_**`= False`: _bool_  
If `True`, the hook is executed right after the initialization.

* **_`modifier_key`_**`= MODIFIER_KEY.NONE`: _[MODIFIER_KEY](./MODIFIER_KEY)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to input. For example, **up** becomes **ctrl up**.  
That way the widget can be used in containers, even though those do use the same commands for navigation.

* **_`ascending`_**`= True`: _bool_  
If `True`, an upward input **decreases** the value.  
If `False`, an upward input **increases** the value.

* **_`return_unused_navigation_input`_**`= True`: _bool_  
If the minimum has been reached and an attempt is made to select an even smaller value, the input is normally not swallowed by the widget, but passed on so that other widgets can interpret it. This may result in transferring the focus.

* **_`topBar_align`_**`= "center"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`.

* **_`topBar_endCovered_prop`_**`= ("▲", None, None)`: _indexable_  
Defines the appearance of the bar at the top when the current value is **not** the minimum / maximum. There are two color schemes, depending on whether the widget has the focus or not.  
Expects an `indexable` like `("text", "palette_entry_when_focus", "palette_entry_when_offFocus")`.
  * `"text"` embraces characters such as `"▼▲"`, `"ᐁᐃ"`, `"↓↑"`, `"⇩⇧"` or `"⬇⬆"`.  
  * `"palette_entry_when_*"` can be `None` or a `str` that corresponds to a palette entry.

* **_`topBar_endExposed_prop`_**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop`. Defines the appearance of the bar at the top when the current value **is** the minimum / maximum.

* **_`bottomBar_align`_**`= "center"`: _str_  
See parameter `topBar_align`.

* **_`bottomBar_endCovered_prop`_**`= ("▼", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop` (applied to the bottom).

* **_`bottomBar_endExposed_prop`_**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endExposed_prop` (applied to the bottom).

* **_`display_syntax`_**`= "{}"`: _str_  
The specified `str` is modified via [`str.format()`](https://docs.python.org/3.4/library/stdtypes.html#str.format). That way `"{}"` is replaced by the current value, to allow formatting it. (See example [Display formatted value](#display-formatted-value).)  

* **_`display_align`_**`= "center"`: _str_  
See parameter `topBar_align`.

* **_`display_prop`_**`= None`: _indexable_  
Defines the color scheme of the display part depending on whether the widget has the focus or not.  
Expects an `indexable` like `("palette_item_when_focus", "palette_item_when_offFocus")`.
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.


## Methods

* **`get_value()`** -> _int_  
Returns the selected value.

* **`set_value(value)`** -> _None_  
If the new value is within the valid range (min <= new_val <= max), the displayed value is changed to it.  
If the new value is invalid, a ValueError is raised.
  * **`value`**: _int_

* **`set_to_minimum()`** -> _None_  
Convenience method, that changes the current value to the minimum.

* **`set_to_maximum()`** -> _None_  
Convenience method, that changes the current value to the maximum.

* **`set_minimum()`** -> _None_  
Changes the minimum value. If the current value is less than the new minimum, `set_to_minimum()` is invoked.

* **`set_maximum()`** -> _None_  
Changes the maximum value. If the current value is greater than the new maximum, `set_to_maximum()` is invoked.

* **`minimum_is_selected()`** -> _bool_  
Convenience method, that returns `True` is the selected value is the minimum.

* **`maximum_is_selected()`** -> _bool_  
Convenience method, that returns `True` is the selected value is the maximum.

### Internal methods

* **`render(size, focus=False)`** -> _[urwid.Canvas](http://urwid.org/reference/canvas.html#canvas)_  
Has been overridden to perform the appearance update and add the bars.
  * **`size`**: _iterable_
  * **`focus`**: _bool_

* **`keypress(size, key)`** -> _str_ / _None_  
Has been overridden to interpret additional keys and, if necessary, swallow unused keystrokes.
  * **`size`**: _iterable_
  * **`key`**: _str_

* **`mouse_event(size, event, button, col, row, focus)`** -> _bool_  
Has been overridden to add the logic for the navigation via mouse.  
  * **`size`**: _iterable_
  * **`event`**: _str_
  * **`button`**: _int_
  * **`col`**: _int_
  * **`row`**: _int_
  * **`focus`**: _bool_

* **`_change_value(summand)`** -> _bool_  
Changes the current value depending on the constructor parameter `ascending` and, if necessary, swallows the unused input.
  * **`summand`**: _int_

## Variables

* **_`on_selection_change`_**`= None`: _callable_ / _None_  
See constructor parameter `on_selection_change`.

### Internal variables

* **_`_value`_**: _int_  
See constructor parameter `value`.

* **_`_minimum`_**: _int_  
See constructor parameter `min_v`.

* **_`_maximum`_**: _int_  
See constructor parameter `max_v`.

* **_`_step_len`_**: _int_  
See constructor parameter `step_len`.

* **_`_jump_len`_**: _int_  
See constructor parameter `jump_len`.

* **_`_modifier_key`_**: _[MODIFIER_KEY](./MODIFIER_KEY)_  
See constructor parameter `modifier_key`.

* **_`_ascending`_**: _bool_  
See constructor parameter `ascending`.

* **_`_return_unused_navigation_input`_**: _bool_  
See constructor parameter `return_unused_navigation_input`.

* **_`_top_bar`_**: _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
A [`urwid.Text`](http://urwid.org/reference/widget.html#text) widget, which is wrapped in an `urwid.AttrMap`.

* **_`_bottom_bar`_**: _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
See variable `_top_bar`.

* **_`_topBar_endCovered_markup`_**: _str_  
The markup of the bar at the top when the first list item is **not** visible.

* **_`_topBar_endCovered_focus`_**: _dict_  
During the initialization of [`urwid.AttrMap`](http://urwid.org/reference/widget.html#attrmap), the value can be passed as non-dict. After initializing, its value can be manipulated by passing a `dict`.  
This is used to change the appearance of the bar at the top when the widget does **have** the focus.

* **_`_topBar_endCovered_offFocus`_**: _dict_  
This is used to change the appearance of the bar at the top when the widget does **not** have the focus.

* **_`_topBar_endExposed_markup`_**: _str_  
See variable `_topBar_endCovered_markup`.

* **_`_topBar_endExposed_focus`_**: _dict_  
See variable `_topBar_endCovered_focus`.

* **_`_topBar_endExposed_offFocus`_**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **_`_bottomBar_endCovered_markup`_**: _str_  
See variable `_topBar_endCovered_markup`.

* **_`_bottomBar_endCovered_focus`_**: _dict_  
See variable `_topBar_endCovered_focus`.

* **_`_bottomBar_endCovered_offFocus`_**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **_`_bottomBar_endExposed_markup`_**: _str_  
See variable `_topBar_endCovered_markup`.

* **_`_bottomBar_endExposed_focus`_**: _dict_  
See variable `_topBar_endCovered_focus`.

* **_`_bottomBar_endExposed_offFocus`_**: _dict_  
See variable `_topBar_endCovered_offFocus`.

* **_`_display_syntax`_**: _str_  
See constructor parameter `display_syntax`.

* **_`_display`_**: _[SelectableRow](./SelectableRow)_  
A `SelectableRow`, that is used to display the current value.


***


# Controls

* **up** (**↑**) or **down** (**↓**) to move `step_len`.  

* **page up/down** or **mouse wheel up/down** to move `jump_len`.

* **home** or **end** to jump to the minimum / maximum.

* The behavior can be changed by passing a [`MODIFIER_KEY`](./MODIFIER_KEY) so that in addition to the navigation keys a corresponding modifier must be pressed. See constructor parameter `modifier_key`.


***


# Examples
The module [`examples`](https://github.com/Ezio-Sarthak/urwid_picker_widgets/tree/master/examples) include an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

## Template

The following examples focus on the creation of `IntegerPicker`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_picker_widgets import IntegerPicker, MODIFIER_KEY        # installed via pip
    import urwid                                                            # installed via pip

    # Color schemes that specify the appearance off focus and in focus.
    PALETTE = [("reveal_focus",              "black",             "white"),
               ("ip_display_focus",          "black",             "brown",   "standout"),
               ("ip_display_offFocus",       "white",             "black"),
               ("ip_barActive_focus",        "light gray",        ""),
               ("ip_barActive_offFocus",     "black",             ""),
               ("ip_barInactive_focus",      "dark gray",         ""),
               ("ip_barInactive_offFocus",   "black",             "")]

    # insert example here

    loop = urwid.MainLoop(urwid.Filler(ip, "top"),
                          PALETTE)
    loop.run()

To quit the test program, press **ctrl + c**.

## Minimal

    ip = IntegerPicker(0,
                       display_prop=("reveal_focus", None))    # By default, the widget is not highlighted!

![Demonstration of example 'Minimal'](images/integer_picker/minimal.png)

## Descending Order

    ip = IntegerPicker(0,
                       ascending=False,
                       display_prop=("reveal_focus", None))    # By default, the widget is not highlighted!

![Demonstration of example 'Descending Order'](images/integer_picker/descending_order.png)

## Change limits

    ip = IntegerPicker(0,
                       min_v=0,
                       max_v=99,
                       display_prop=("reveal_focus", None))    # By default, the widget is not highlighted!

![Demonstration of example 'Change limits'](images/integer_picker/change_limits.png)

## Display formatted value

    ip = IntegerPicker(0,
                       display_syntax="{:04,}",
                       display_prop=("reveal_focus", None))    # By default, the widget is not highlighted!

![Demonstration of example 'Display formatted value'](images/integer_picker/display_formatted_value.png)

## Styled
    ip = IntegerPicker(0,
                       topBar_endCovered_prop=("ᐃ", "ip_barActive_focus", "ip_barActive_offFocus"),
                       topBar_endExposed_prop=("───", "ip_barInactive_focus", "ip_barInactive_offFocus"), 
                       bottomBar_endCovered_prop=("ᐁ", "ip_barActive_focus", "ip_barActive_offFocus"), 
                       bottomBar_endExposed_prop=("───", "ip_barInactive_focus", "ip_barInactive_offFocus"),
                       display_prop=("ip_display_focus", "ip_display_offFocus"))

![Demonstration of example 'Styled'](images/integer_picker/styled.png)

## In context with other widgets

This example is not executed in the context described above, but stands alone.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    from urwid_picker_widgets import IntegerPicker, MODIFIER_KEY        # installed via pip
    import urwid                                                            # installed via pip

    # Color schemes that specify the appearance off focus and in focus.
    PALETTE = [("reveal_focus",              "black",             "white"),
               ("ip_display_focus",          "black",             "brown",   "standout"),
               ("ip_display_offFocus",       "white",             "black"),
               ("ip_barActive_focus",        "light gray",        ""),
               ("ip_barActive_offFocus",     "black",             ""),
               ("ip_barInactive_focus",      "dark gray",         ""),
               ("ip_barInactive_offFocus",   "black",             "")]

    ip = IntegerPicker(0,
                       modifier_key=MODIFIER_KEY.CTRL,
                       return_unused_navigation_input=False,
                       display_prop=("reveal_focus", None))

    pile = urwid.Pile([urwid.Text("The IntegerPicker responds only if 'ctrl' is pressed."),
                       urwid.Divider(" "),
                       urwid.Button("a button"),
                       ip,
                       urwid.Button("another button")])

    loop = urwid.MainLoop(urwid.Filler(pile, "top"),
                          PALETTE)
    loop.run()

![Demonstration of example 'In context with other widgets'](images/integer_picker/stand_alone.png)


***


# Design decisions

* The purpose of the widget is to make a larger range of numbers selectable without generating all values as list entries, as this can be time consuming.

* For lack of meaningful limits, I used the two extreme index values.

* If the selection changes and a callable was passed to the constructor, a hook is executed.  
Optionally, the initialization can also be considered as a selection change.

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a [`MODIFIER_KEY`](./MODIFIER_KEY) can be passed. If so the widget will only  respond to a navigation key stroke if the appropriate modifier is additionally pressed (**up** -> **ctrl up**).

* `return_unused_navigation_keystroke` can be used to make scrolling more convenient, as the arrow keys can be held pressed down without allowing the focus to move to the next widget.

* The widget does not display the number directly, but uses the `display_syntax` string on which [`str.format()`](https://docs.python.org/3.4/library/stdtypes.html#str.format) is called.  
This makes it possible to format the number for better readability. See example [Display formatted value](#display-formatted-value).

* The bars indicating that some elements are currently out of view are really just [`urwid.Text`](http://urwid.org/reference/widget.html#text) widgets, that are wrapped in [`urwid.AttrMap`](http://urwid.org/reference/widget.html#attrmap).

* The change of the appearance takes place in the `render()` method. That way it is possible to respond dynamically to changes in the size of the terminal.
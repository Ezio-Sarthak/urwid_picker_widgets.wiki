It seems that the python library [`urwid`](http://urwid.org/index.html) did not include a date picker (state of 2018). The original creator of this library is [AFoeee](https://github.com/AFoeee).

![Demonstration of DatePicker](images/date_picker/date_picker.png)


***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Optional parameters](#optional-parameters)
   2. [Enumerations](#enumerations)
      1. [DatePicker.DAY_FORMAT](#datepickerday_format)
      2. [DatePicker.PICKER](#datepickerpicker)
      3. [DatePicker.RANGE](#datepickerrange)
   3. [Methods](#methods)
      1. [Internal methods](#internal-methods)
   4. [Variables](#variables)
      1. [Internal variables](#internal-variables)
2. [Controls](#controls)
3. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
   3. [Not Today](#not-today)
   4. [Only Future](#only-future)
   5. [No modifier key](#no-modifier-key)
   6. [Modifier key: 'shift'](#modifier-key-shift)
   7. [Numerical months](#numerical-months)
   8. [Two digit day](#two-digit-day)
   9. [Different picker arrangement](#different-picker-arrangement)
   10. [ISO-8601](#iso-8601)
   11. [Stylish](#stylish)
   12. [Compact](#compact)
   13. [Other ratio](#other-ratio)
   14. [ISO-8601 + Styled + Compact](#iso-8601--styled--compact)
   15. [Labeled Pickers](#labeled-pickers)
   16. [Rest of 2021](#rest-of-2021)
4. [Design Decisions](#design-decisions)


***


# Implementation

## Constructor

### Optional parameters

* **_`initial_date`_**`= datetime.date.today()`: _[datetime.date](https://docs.python.org/3/library/datetime.html#datetime.date)_ / _[datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime.datetime)_  
The date that is selected after the initialization.  
This is the start/end of the date pool if a limitation is specified via the parameter `date_range`.

* **_`date_range`_**`= DatePicker.RANGE.ALL`: _[DatePicker.RANGE](#datepickerrange)_  
Limits the date pool. The initial date is always within this pool.

* **_`month_names`_**`= calendar.month_name`: _indexable_  
Expects something `indexable` with 13 `str` elements.  
The first element is ignored and only serves the purpose of making the index equal to the numeric representation of a month ('January' corresponds to '1', and so on).

* **_`day_names`_**`= calendar.day_abbr`: _indexable_  
Expects something `indexable` with 7 `str` elements.

* **_`day_format`_**`= (DatePicker.DAY_FORMAT.WEEKDAY, DatePicker.DAY_FORMAT.DAY_OF_MONTH)`: _iterable_  
The [`DatePicker.DAY_FORMAT`](#datepickerday_format) values of the `iterable` are translated into columns of the day picker.  
For example, `[DatePicker.DAY_FORMAT.WEEKDAY, DatePicker.DAY_FORMAT.DAY_OF_MONTH]` may result in `Sa 9`.  

* **_`columns`_**`= (DatePicker.PICKER.DAY, DatePicker.PICKER.MONTH, DatePicker.PICKER.YEAR)`: _iterable_  
The passed `iterable` is cloned and all [`DatePicker.PICKER`](#datepickerpicker) values are replaced with references to the corresponding pickers.  
The updated `iterable` is then passed to the constructor of [`urwid.Columns`](http://urwid.org/reference/widget.html#columns).
 
* **_`modifier_key`_**`= MODIFIER_KEY.CTRL`: _[MODIFIER_KEY](./MODIFIER_KEY)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to input. For example, **up** becomes **ctrl up**.  
That way the widget can be used in containers, even though those do use the same commands for navigation.

* **_`return_unused_navigation_input`_**`= False`: _bool_  
If the minimum value of a picker has been reached and an attempt is made to select an even smaller value, the input is not swallowed by the widget, but passed on so that other widgets can interpret it. This may result in transferring the focus.

* **_`year_jump_len`_**`= 50`: _int_  
The year picker is changed by this value when **page up/down** or **mouse wheel up/down** (+ modifier) is inputted.

* **_`space_between`_**`= 2`: _int_  
The space between each picker.

* **_`min_width_each_picker`_**`= 9`: _int_  
Minimum width for each picker.

* **_`year_align`_**`= "center"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`.

* **_`month_align`_**`= "center"`: _str_  
See parameter `year_align`.

* **_`day_align`_**`= "center"`: _str_  
See parameter `year_align`.

* **_`topBar_align`_**`= "center"`: _str_  
See parameter `year_align`.

* **_`topBar_endCovered_prop`_**`= ("▲", None, None)`: _indexable_  
Defines the appearance of the bar at the top when the first item is **not** visible. There are two color schemes, depending on whether the widget has the focus or not.  
Expects an `indexable` like `("text", "palette_entry_when_focus", "palette_entry_when_offFocus")`.
  * `"text"` embraces characters such as `"▼▲"`, `"ᐁᐃ"`, `"↓↑"`, `"⇩⇧"` or `"⬇⬆"`.  
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.

* **_`topBar_endExposed_prop`_**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop` with the difference that the first list item **is** visible.

* **_`bottomBar_align`_**`= "center"`: _str_  
See parameter `year_align`.

* **_`bottomBar_endCovered_prop`_**`= ("▼", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop`.

* **_`bottomBar_endExposed_prop`_**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endExposed_prop`.

* **_`highlight_prop`_**`= (None, None)`: _indexable_  
Defines the color scheme of the display part depending on whether the corresponding picker has the focus or not.  
Expects an `indexable` like `("palette_item_when_focus", "palette_item_when_offFocus")`.
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.


## Enumerations

### DatePicker.DAY_FORMAT

These values are passed to the constructor parameter `day_format` and translate into columns of the day picker.

###### Enum values:

* **_`DAY_OF_MONTH`_**`= 1`  
A numerical value that represents the day of the month.

* **_`DAY_OF_MONTH_TWO_DIGIT`_**`= 2`  
See enum value `DAY_OF_MONTH` with the difference that single-digit numbers are padded with a leading zero.

* **_`WEEKDAY`_**`= 3`  
One of the days of the week, as defined by the constructor parameter `day_names`.

### DatePicker.PICKER

These values are passed to the constructor parameter `columns` to define the arrangement of the pickers.  

###### Enum values: 

* **_`YEAR`_**`= 1`  
Is replaced with a reference to the actual year picker.

* **_`MONTH`_**`= 2`  
See enum value `YEAR`.

* **_`DAY`_**`= 3`  
See enum value `YEAR`.

### DatePicker.RANGE

These values are passed to the constructor parameter `date_range` to limit the date pool.

###### Enum values:

* **_`ALL`_**`= 1`  
From `0001-01-01` to `9999-12-31`.

* **_`ONLY_PAST`_**`= 2`  
From `0001-01-01` to initial date.

* **_`ONLY_FUTURE`_**`= 3`  
From initial date to `9999-12-31`.


## Methods

* **`get_date()`** -> _[datetime.date](https://docs.python.org/3/library/datetime.html#datetime.date)_  
Returns a `datetime.date` object.

* **`set_date(date)`** -> _None_  
Changes the displayed date to the specified one.
  * **`date`**: _[datetime.date](https://docs.python.org/3/library/datetime.html#datetime.date)_ / _[datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime.datetime)_

### Internal methods

* **`_generate_item(cols, *, align="center")`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
Returns a list item, which is used in the day picker and month picker.
  * **`cols`**: _list_like_object_
  * **`align`**: _str_ 

* **`_generate_months(start=1, end=12)`** -> _list_  
Returns a list of month items.
  * **`start`**: _int_
  * **`end`**: _int_

* **`_generate_days(year, month)`** -> _list_   
Returns a list of day items. The appearance depends on the constructor parameter `day_format`.
  * **`year`**: _int_
  * **`month`**: _int_

* **`_year_has_changed(previous_year, current_year)`** -> _None_  
Every time the year is changed, this method is called. It checks whether a shortened month list has to be set in the month picker and updates the day picker.
  * **`previous_year`**: _int_ 
  * **`current_year`**: _int_ 

* **`_month_has_changed(previous_position, current_position, *, previous_year=None)`** -> _None_  
Every time the month is changed, this method is called. It updates the day picker.  
The parameter `previous_year` is used when called from the method `_year_has_changed()`.
  * **`previous_position`**: _int_
  * **`current_position`**: _int_
  * **`previous_year`**: _int_ / _None_

## Variables

### Internal variables

* **_`_initial_year`_**: _int_  
The year part of the constructor parameter `initial_date`.

* **_`_initial_month`_**: _int_  
See variable `_initial_year`.

* **_`_initial_day`_**: _int_  
See variable `_initial_year`.

* **_`_date_range`_**: _[DatePicker.RANGE](#datepickerrange)_  
See constructor parameter `date_range`.

* **_`_month_names`_**: _indexable_  
See constructor parameter `month_names`.

* **_`_day_names`_**: _indexable_  
See constructor parameter `day_names`.

* **_`_day_format`_**: _iterable_  
See constructor parameter `day_format`.

* **_`_month_align`_**: _str_  
See constructor parameter `month_align`.

* **_`_day_align`_**: _str_  
See constructor parameter `day_align`.

* **_`_item_attr`_**: _dict_  
The default style of a list entry.

* **_`_month_list`_**: _list_  
A full list of months.

* **_`_shortened_month_list`_**: _list_  
A shortened list of months that is used when the date pool is limited via the constructor parameter `date_range`.

* **_`_year_picker`_**: _[IntegerPicker](./IntegerPicker)_  
The year picker widget.

* **_`_month_picker`_**: _[IndicativeListBox](./IndicativeListBox)_  
The month picker widget.

* **_`_day_picker`_**: _[IndicativeListBox](./IndicativeListBox)_  
The day picker widget.


***


# Controls

* By default, in addition to the navigation commands listed below, **`ctrl`** must be pressed so that the pickers respond.  
This can be changed via the constructor parameter `modifier_key`.

* **up** (**↑**) or **down** (**↓**) to change the value by one.

* **page up/down** or **mousewheel up/down** to jump a certain amount.  
This does only make a difference for the year picker.

* **home** or **end** to jump to the corresponding end.


***


# Examples

The module [`examples`](https://github.com/Ezio-Sarthak/urwid_picker_widgets/tree/master/examples) include an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

## Template

The following examples focus on the creation of the `DatePicker`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    import calendar
    import datetime
    from urwid_picker_widgets import DatePicker, MODIFIER_KEY      # installed via pip
    import urwid                                                       # installed via pip

    # Color schemes that specify the appearance off focus and on focus.
    PALETTE = [("reveal_focus",             "black",            "white"),
               ("dp_barActive_focus",       "light gray",       ""),
               ("dp_barActive_offFocus",    "black",            ""),
               ("dp_barInactive_focus",     "dark gray",        ""),
               ("dp_barInactive_offFocus",  "black",            ""),
               ("dp_highlight_focus",       "black",            "brown",   "standout"),
               ("dp_highlight_offFocus",    "white",            "black")]


    # insert example here

    pile = urwid.Pile([urwid.Text("press additionally the key modifier (default is 'ctrl')."),
                       urwid.Divider(" "),
                       dp])
            
    loop = urwid.MainLoop(urwid.Filler(pile, "top"),
                          PALETTE)
    loop.run()

To quit the test program, press **ctrl + c**.

## Minimal
    
    dp = DatePicker(highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!
![Demonstration of example 'Minimal'](images/date_picker/minimal.png)

## Not Today
    not_today = datetime.date(2018, 2, 20)

    dp = DatePicker(initial_date=not_today,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Not today'](images/date_picker/not_today.png)

## Only Future
    
    dp = DatePicker(date_range=DatePicker.RANGE.ONLY_FUTURE,      # Limits the date pool to future dates
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Only Future'](images/date_picker/only_future.png)

## No modifier key

    dp = DatePicker(modifier_key=MODIFIER_KEY.NONE,
                highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

## Modifier key: 'shift'
    dp = DatePicker(modifier_key=MODIFIER_KEY.SHIFT,
                highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

## Numerical months

    dp = DatePicker(month_names=[str(i) for i in range(13)],      # pass a list with strings
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Numerical months'](images/date_picker/numerical_months.png)

## Two digit day

    dp = DatePicker(day_format=[DatePicker.DAY_FORMAT.DAY_OF_MONTH_TWO_DIGIT],
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Two digit day'](images/date_picker/two_digit_day.png)

## Different picker arrangement

    dp = DatePicker(columns=(DatePicker.PICKER.YEAR, DatePicker.PICKER.MONTH, DatePicker.PICKER.DAY),
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Different picker arrangement'](images/date_picker/different_picker_management.png)

## ISO-8601

    dp = DatePicker(month_names=[str(i).zfill(2) for i in range(13)],
                    day_format=[DatePicker.DAY_FORMAT.DAY_OF_MONTH_TWO_DIGIT],
                    columns=(DatePicker.PICKER.YEAR, DatePicker.PICKER.MONTH, DatePicker.PICKER.DAY),
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'ISO-8601'](images/date_picker/iso_8601.png)

## Stylish

    dp = DatePicker(topBar_endCovered_prop=("ᐃ", "dp_barActive_focus", "dp_barActive_offFocus"),
                    topBar_endExposed_prop=("───", "dp_barInactive_focus", "dp_barInactive_offFocus"),
                    bottomBar_endCovered_prop=("ᐁ", "dp_barActive_focus", "dp_barActive_offFocus"),
                    bottomBar_endExposed_prop=("───", "dp_barInactive_focus", "dp_barInactive_offFocus"),
                    highlight_prop=("dp_highlight_focus", "dp_highlight_offFocus"))

![Demonstration of example "stylish"](images/date_picker/stylish.png)

## Compact

    dp = DatePicker(month_names=[str(i) for i in range(13)],
                    day_format=[DatePicker.DAY_FORMAT.DAY_OF_MONTH_TWO_DIGIT],
                    columns=((4, DatePicker.PICKER.DAY), (4, DatePicker.PICKER.MONTH), (6, DatePicker.PICKER.YEAR)),
                    min_width_each_picker=4,
                    space_between=1,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Compact'](images/date_picker/compact.png)

## Other ratio

    dp = DatePicker(day_format=[DatePicker.DAY_FORMAT.DAY_OF_MONTH_TWO_DIGIT],
                    columns=(("weight", 1, DatePicker.PICKER.DAY), ("weight", 2, DatePicker.PICKER.MONTH), ("weight", 2, DatePicker.PICKER.YEAR)),
                    min_width_each_picker=4,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Other ratio'](images/date_picker/other_ratio.png)

## ISO-8601 + Styled + Compact

    dp = DatePicker(month_names=[str(i).zfill(2) for i in range(13)],
                    day_format=[DatePicker.DAY_FORMAT.DAY_OF_MONTH_TWO_DIGIT],
                    columns=((6, DatePicker.PICKER.YEAR), (4, DatePicker.PICKER.MONTH), (4, DatePicker.PICKER.DAY)),
                    min_width_each_picker=4,
                    space_between=1,
                    topBar_endCovered_prop=("ᐃ", "dp_barActive_focus", "dp_barActive_offFocus"),
                    topBar_endExposed_prop=("───", "dp_barInactive_focus", "dp_barInactive_offFocus"),
                    bottomBar_endCovered_prop=("ᐁ", "dp_barActive_focus", "dp_barActive_offFocus"),
                    bottomBar_endExposed_prop=("───", "dp_barInactive_focus", "dp_barInactive_offFocus"),
                    highlight_prop=("dp_highlight_focus", "dp_highlight_offFocus"))

![Demonstration of example 'ISO-8601 + Styled + compact'](images/date_picker/iso_styled_compact.png)

## Labeled Pickers

    day_label = urwid.Filler(urwid.Text("day:", "right"))
    boxed_day_label = urwid.BoxAdapter(day_label, 3)

    month_label = urwid.Filler(urwid.Text("month:", "right"))
    boxed_month_label = urwid.BoxAdapter(month_label, 3)

    year_label = urwid.Filler(urwid.Text("year:", "right"))
    boxed_year_label = urwid.BoxAdapter(year_label, 3)

    columns = (boxed_day_label, DatePicker.PICKER.DAY,
               boxed_month_label, DatePicker.PICKER.MONTH,
               boxed_year_label, DatePicker.PICKER.YEAR)

    dp = DatePicker(month_names=[str(i) for i in range(13)],
                    day_format=[DatePicker.DAY_FORMAT.DAY_OF_MONTH],
                    columns=columns,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstraion of example 'Labeled pickers'](images/date_picker/labeled_pickers.png)

## Rest of 2021

    year = urwid.Filler(urwid.Text("2021", "center"))
    boxed_year = urwid.BoxAdapter(year, 3)

    dp = DatePicker(datetime.date(2021, 3, 21),
                    date_range=DatePicker.RANGE.ONLY_FUTURE,
                    columns=(DatePicker.PICKER.DAY, DatePicker.PICKER.MONTH, boxed_year),
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstraion of example 'Rest of 2021'](images/date_picker/rest_of_2021.png)


***


# Design decisions

* The constructor parameters `month_names` and `day_names` are by default initialized with lists obtained from the `calendar` module. These lists are generated using the **locale** and should therefore correspond to the system language of the user.

* The presentation of months and weekdays can be changed by passing alternative values (e.g. abbreviations or numerical representations).

* Since there are different needs regarding the appearance of the day picker, an iterable can be passed to the constructor parameter `day_format`, which allows a customization of the presentation.

* The constructor parameter `columns` expects an `iterable`. It gets cloned and all [`DatePicker.PICKER`](#datepickerpicker) values get replaced by their corresponding picker. The modified `iterable` is then passed to [`urwid.Columns`](http://urwid.org/reference/widget.html#columns).  
This allows it to inject other widgets into the date picker. See example [Labeled pickers](#labeled-pickers) or [Rest of 2021](#rest-of-2021).

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a [`MODIFIER_KEY`](./MODIFIER_KEY) can be passed. If so the widget will only  respond to the key stroke if the appropriate modifier is additionally pressed (**up** -> **ctrl up**).

* Because each year usually has the same number of months, there is a list of month values, which is more or less always used.  
The exception is when the date range is limited, because then the first or last year may have a shortened month list. This shortened list is generated at the beginning and used in the appropriate cases.

* Since only a relatively small section of the year range (1 - 9999) is likely to be used, the year picker is implemented as an [`IntegerPicker`](./IntegerPicker) and generates the values only when they are needed.

* Day picker and month picker are actually [`IndicativeListBox`](./IndicativeListBox) widgets. To mimic a selection widget, they are wrapped in a [`urwid.BoxAdapter`](http://urwid.org/reference/widget.html#boxadapter) with size 3. Since two rows are used for the bars, this size makes exactly one list item visible.
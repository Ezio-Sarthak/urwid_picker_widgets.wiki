Represents modifier keys such as **ctrl**, **shift** and so on. 

Not every combination of modifier and key is useful.

The original creator of this library is [AFoeee](https://github.com/AFoeee).

***


### Contents

1. [Implementation](#implementation)
   1. [Enum values](#enum-values)
   2. [Methods](#methods)


***


# Implementation

## Enum values:

* **_`NONE`_**`= ""`  
Represents **no modifier**.

* **_`SHIFT`_**`= "shift"`  
Represents **shift**.

* **_`ALT`_**`= "meta"`  
Represents **alt**.

* **_`CTRL`_**`= "ctrl"`  
Represents **control**.
 
* **_`SHIFT_ALT`_**`= "shift meta"`  
Represents **shift + alt**.

* **_`SHIFT_CTRL`_**`= "shift ctrl"`  
Represents **shift + control**.

* **_`ALT_CTRL`_**`= "meta ctrl"`  
Represents **alt + control**.

* **_`SHIFT_ALT_CTRL`_**`= "shift meta ctrl"`  
Represents **shift + alt + control**.


## Methods
* **`append_to(text, separator=" ")`** -> _str_  
Adds the respective modifier behind the `text` and returns the result.
  * **`text`**: _str_  
  * **`separator`**: _str_  

* **`prepend_to(text, separator=" ")`** -> _str_  
Adds the respective modifier in front of `text` and returns the result.
  * **`text`**: _str_  
  * **`separator`**: _str_  
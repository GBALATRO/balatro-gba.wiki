_Consistency is key_

---

# Indentation
- Use "Allman" style for everything
- Use 4-spaces, **NO TABS**
```c
void thank_programmer(void)
{
    printf("Thank you for reading this guide.\n");
}
```

# Variables
## Local variables (Within functions):
- Use `snake_case`
- Ex: `foo_bar_rulez`, `cool_local_var`
## Global variables (Variables declared in headers with `extern`):
- Use `snake_case` 
- Prefix with `g_` to avoid collisions
- Ex: `g_game_state`, `g_lookup_table`
## Static file-scoped variables (`static vars` at the top of a implementation file):
- Use `snake_case`
- Prefix with `s_` 
- Ex: `s_counter`,`s_deadline_timer`
## Static function-scoped variables:
- Use `snake_case`
- Prefix with `s_` 
- Ex: `s_counter`,`s_registry`
## Constants/ `#define` macros:
- All caps with underscores.
- Ex: `MAX_BUFFER_SIZE`,`DEFAULT_X_VAL`

## Best practices for variables
- Use clear names outside of local variables: `a` and `tmp` should never be used outside of a snippet in a function, for example.
- When sensible, prefix pointers with `p_`. For example, you should always do it when making a pointer from a variable in the same function:

> ```c
> int num = 0;
> int* p_num = &num;
> ```

# Functions
## General functions:
- Use `snake_case`
- Prefer a "verb-noun" naming style
- Ex: `init_device()`,`read_header()`
## Static (private) functions:
- Use snake_case,
- Prefer a "verb-noun" naming style
- When it makes sense stylistically, prefix with s 's_'. Many static functions don't have this because they move around and may become unstatic, use the 's_' prefix to convey the function should stay static.
- Ex: `s_send_bytes()`,`s_clean_cache()`

# Types
## Structs:
- Struct names use `PascalCase`
- Struct members use `camel_case`
- Use `typedef` declaration
- Ex:
> ```c
> typedef struct 
> {
>    char* name;
>    float complex_val;
>    int x, y; 
> } NamedPoint;
> ```
> ```c
>typedef struct 
>{
>    int a, b, c;
>    enum MyType type;
>    union SharedDataType data;
>} ComplexStruct;
> ```

## Enum:
- Enum names use `PascalCase`
- Do not use `typedef` declaration
- Members must have format `<ENUM_TYPE>_<VAL>`
- Last member must be `<ENUM_TYPE>_MAX`
- Ex:
> ```c
> enum SpriteType 
> {
>     SPRITE_TYPE_BIG,
>     SPRITE_TYPE_SILLY,
>     SPRITE_TYPE_SMALL,
>     SPRITE_TYPE_MAX,
> };
> ```
> ```c
> enum MessageDataType 
> {
>     MESSAGE_DATA_INT,
>     MESSAGE_DATA_CHAR,
>     MESSAGE_DATA_MAX,
> };
> ```

## Unions:
- Union names use `PascalCase`
- Struct members use `camel_case`
- Do not use `typedef` declaration
- Ex:
> ```c
> union MessageData
> {
>     char byte;
>     int word;
>     float dont_use_floats;
> };
> ```
> ```c
> union EnemyData 
> {
>    Vec2D speed;
>    int attack_power;
> };
> ```

# Miscellaneous
- **Use left pointer assignment**: 
> ```c
> // do this
> List* list;
> // don't do this
> List *list;
> ```

- **NO `extern`**: Avoid at all costs. If a variable is statically scoped in an implementation file, use a `getter/setter` pattern. E.g.:

> ```c
> // myfile.h
> int get_score(void);
> void set_score(int score); 
> ```
> ```c
> // myfile.c
> static int local_score;
> int get_score(void) { return local_score; }
> void set_score(int score) { local_score = score; }
> ```

- Specify no function parameters with `(void)`

> You can tell the compiler that no parameters are passed to a function.
> By default `()` means "unspecified parameters" and `(void)` means no parameters.
> Practically, this means that:
> ```c
> void foo();
> void bar(void);
> ...
> foo(123); // no error when compiling
> bar(123); // error when compiling
> ```

- Order of declarations

> Implementation files should be consistently organized by this order of declarations:
> ```txt
> 1. Macros
> 2. enums
> 3. unions
> 4. structs
> 5. static variable declarations (const first)
> 6. static function declarations
> 7. header function implementations
> 8. static function implementations
> ```

- 100 Column Limit
To keep diffs reasonable when doing reviews, there can only be 100 columns in a line. It's encouraged to put long comments above code rather than after the semicolon to keep within the column limit.

- When going over the 100 column limit in either function call or declaration, each respective argument/parameter must be in a single line:
e.g:
```c
// BAD
void cool_function_that_does_a_lot(int var, char* name, fixed target, enum GamerState state, int now_this_is_getting_ridiculous);
// GOOD
void cool_function_that_does_a_lot(
    int var, 
    char* name, 
    fixed target, 
    enum GamerState state, 
    int now_this_is_getting_ridiculous
);
```

Vertical rulers in the editor are recommended to help keep this limit in mind.
VSCode has the following setting for that
```
"editor.rulers": [100]
```

- For all **file-scoped static functions** declare functions separately at the top of the file. This is preferred so functions don't become dependent on where `static` functions are defined, and it provides a _table of contents_ for the file.
```c
static void s_cool_function(void);

...

static void s_cool_function()
{
    printf("Thanks for being cool\n");
}
```

- When declaring a function with no parameters, insert a `void` instead. This helps the compiler catch "unspecified parameters". See: https://stackoverflow.com/questions/18376783/fvoid-meaning-no-parameters-in-c11-or-c
```c
// You only have to do so in the declaration
void s_foo_bar(void);

...

// though you can do it when defining the function, this would be okay:
// s_foo_bar(void)
// But let's not get too specific this is also fine so long as the declaration has that void
void s_foo_bar() 
{
  ...
}

```

- Prefer explicit declarations
  - **Avoid the use of `auto`**, it will compile and run with `auto`, but strong types are preferred for visibility. 
  - **Always set default values**, never assume values:
> ```c
> // BAD
> bool first, second;
> bool first, second = 0;
> // GOOD
> bool first = 0;
> bool second = 0;
> ```
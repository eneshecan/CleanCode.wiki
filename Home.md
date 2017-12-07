Welcome to the CleanCode wiki!

# Requirements

For only C++ language now.

## Basic

### Readability

- [x] Uninitialized variables
- [ ] Unused variables
- [ ] Suggest indentation if doesn't exist
- [x] Suggest that braces should exist in a line on their own to indicate them as a sign of scope
- [ ] Alignment of similar data types
- [x] Analyze length of methods
- [ ] Variable namings
- [ ] const keyword usage
- [x] Encourage less commenting by suggesting using explanatory names
- [ ] Suggest **auto** keyword where data type is very long
- [ ] Suggest typedef for often used data types consist of multiple types
	
### Prevent Bugs

- [x] Avoid unsigned data types
- [ ] Prefer sizeof(varname) to sizeof(type)
- [ ] Destroy objects in orderly in the destructor
- [x] Avoid using namespace directive
- [ ] Define a guard or pragma at the beginning of every header

### Performance

- [ ] **make_shared** instead of **reset** where it is usable
- [ ] **nullptr** instead of **NULL**
- [ ] Suggest const type X = val instead of #define X val

## Advanced

- [ ] Convention consistency

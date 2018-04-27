# Overview

To define a generator, you publicly inherit from the templated `kgen::gen<T,N=0>` class and define `T next()`. Here is an example bare-bones class, which takes in an initial value and increments it each generation, with a constructor and a `next()` function. The parameter `T` represents the return type of the generator's values and the parameter `N` represents the number of generations of lookback to enable.

**Example:**
```cpp
template <typename T>
class foo_gen : public kgen::gen<T> {
   public:
      foo_gen(T var_) : var{var_} {}

   private:
      T next() { return T{++var}; }
      /* state variables for the generator */
      T var;
};
```

`foo_gen` can then be instantiated as follows:
```cpp
foo_gen<int> g{3134};
```

# UML Diagram

![UML](https://i.imgur.com/08XUO3I.png)

# Generators

The user-defined generator has internal access to protected methods of `kgen::gen`. Instances of the user-defined generator can have public methods of `kgen::gen` called on them.

### Helper classes

#### `class reached_eog : public exception`
An exception that can be thrown from within the `next()` method to indicate that the generator should no longer be able to advance, i.e. it has reached EOF on an underlying file, or EOS on some input stream.

## `kgen::gen<T,N>` public methods and members

### `InputIterator` semantics
```cpp
typedef input_iterator_tag iterator_category
typedef T value_type;
typedef T &reference;
typedef T *pointer;
typedef ptrdiff_t difference_type;
```

### Overloaded operators

#### `const T &operator*()`

Returns the current value of the generator. If the generator has reached its end (`next()` threw `reached_eog`), throws `reached_eog`. If the first value has not been read yet, calls `next()` and reads the first value.

#### `gen &operator++()`

Advances the generator and returns a reference to self. If the generator has reached its end before being advanced (`next()` threw `reached_eog`), throws `reached_eog`. If the generator has not had `operator*()` called on it to read its first value, calls `next()` to read it.

#### `bool operator==()`, `bool operator!=()`

Two generators are equal if `gen::at_eog()` returns true for both of them.

### Accessor methods

#### `bool at_eog() const`

Returns whether the generator has reached its end.

### Generator hoisting functions

These functions "hoist" a generator object into a generable object, which holds the generator by reference and provides container semantics (lowercase 'c', since `Container` requires a `ForwardIterator`).

#### `generable forall()`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values.

#### `until_generable until(std::function<bool(T)> f)`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values. The object will set `begin() == end()` when `f(this->operator*())` is true.

#### `until_n_generable until_n(int n)`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values. The object will set `begin() == end()` when `n` values have been yielded.

## `kgen::gen<T,N>` protected methods

### Accessor methods

#### `gen &eog_gen()`

Returns the special end-of-generator generator, with `at_eog() == true`.

#### `const T &prev(int i)`, `template<int I> const T &prev()`

Allow statically and dynamically checked access to the value returned from the `i`-th previous call to `next()` (generator lookback, when `N>0`).

### Constructors

```cpp
template <typename T>
class my_gen : public kgen::gen<T> {
public:
    my_gen() : gen{} {} // (1) - implicitly specified, register no lookbacks
    my_gen() : gen{{lb1,lb2}} {} // (2) - register lb1 and lb2
    my_gen() : gen{10, {lb1,lb2}} {} // (3) - register lb1 and lb2, set all 3 history values to 10
    my_gen() : gen{{1,2,3}, {lb1,lb2}} {} // (4) - register lb1 and lb2, set history values to {1,2,3}
private:
    lookback<T, 3> lb1, lb2;
}
```

#### `gen()`

Default constructor. No lookback variables to register.

#### `gen(initializer_list<lb_ref> _lbs)`

Pass in a sequence of lookback variables (in an initializer-list) to register for updating every generation.

#### `gen(const T& init, initializer_list<lb_ref> _lbs)`

Pass in a sequence of lookback variables (in an initializer-list) to register for updating every generation and initialize any history values in the generator lookback variable with `init`'s value.

#### `gen(const T (&arr)[N], initializer_list<lb_ref> _lbs)`

Pass in a sequence of lookback variables (in an initializer-list) to register for updating every generation and initialize the `N` history values with the array's values.

# Generables

After calling `forall()`,  `until()`, or `until_n()`, we have some type of generable object. All generables share a useful set of methods. The return type of a generable range method is `gen_ref`, an adapter type which wraps around a reference to an arbitrary generator.

## `kgen::generable<T,N>` public methods

### Range methods

#### `gen_ref<T, N> begin() const`

Returns a generator reference wrapper holding the generable's generator object. This object can be any type of generator - `gen`, `until_gen`, `until_n_gen`, `map_gen`, `filter_gen`.

#### `const gen_ref<T, N> &end() const`

Returns a static end of generator object that has `at_eog() == true`.

### Functional methods

#### `map_generable map(F map_fun)`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values. Each value yielded by the underlying generator will have `map_fun` applied to it before it is returned. `map_fun` can return values of any type.

#### `filter_generable filter(function<bool(T)> filter_fun)`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values. Each value yielded by the underlying generator will have `filter_fun` applied to it. The value yielded by the underlying generator is passed on to the user if the function returns true when applied to it.

# Lookback variables

In addition to enabling lookback on values yielded by generators themselves, the library enables declaration of separate variables of type `lookback<T, N>` that take and store `N` previous generations of values of type `T`, and can be used arbitrarily within the user-defined generator class.

## Member functions of `lookback<U, Max=1>`

### Constructors

#### `lookback(const U &init)`

Initializes any history values in the lookback variable with `init`'s value.

#### `lookback(const U(&arr)[Max])`

Initializes all `N` history values with the array's respective value in each of its `N` elements.

### Accessor methods

#### `void bump()`

Increments the lookback type's internal counter - indicates that all new writes should go to the next value. Called at the end of each generator `next()` call, for registered lookback variables.

#### `lookback &operator=(const U &val)`

Assigns a value to the current location in lookback's internal storage.

#### `template<int I> const U &prev()`, `const U &operator[](int i)`

Allow statically and dynamically checked access to the value stored at the `i`-th previous iteration. Throws an exception in the dynamic case if the parameter is non-negative or too small (smaller than the number of history values stored, i.e. `Max`).

#### `const U &operator*()`

Read the currently assigned value. Throws an exception if no value has been assigned yet to this location.
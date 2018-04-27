## Generator definition and implementation

To define a generator, you publicly inherit from the templated `kgen::gen<T>` class and define `T next()`. Here is an example bare-bones class, which takes in an initial value and increments it each generation, with a constructor and a `next()` function.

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

The user-defined generator has internal access to protected methods of `kgen::gen`. Instances of the user-defined generator can have public methods of `kgen::gen` called on them.

### Helper classes

#### `class reached_eog : public exception`
An exception that can be thrown from within the `next()` method to indicate that the generator should no longer be able to advance, i.e. it has reached EOF on an underlying file, or EOS on some input stream.

## `kgen::gen<T>` public methods and members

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

#### `bool at_eog() const`

Returns whether the generator has reached its end.

#### `generable forall()`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values.

#### `until_generable until(Predicate f)`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values. The object will set `begin() == end()` when `f(this->operator*()` is true.

#### `until_n_generable until_n(int n)`

Returns an object that can be used with `begin()`, `end()`, and range-for loops to yield successive generator values. The object will set `begin() == end()` when `n` values have been yielded.

## `kgen::gen<T>` protected methods and members






## Functions supported by `kgen::gen<T>`

#### `iterator kgens::gen::begin()`

An iterator is returned to the next value to be yielded.

#### `iterator kgens::gen::end()`

Iterator corresponding to the end iterator. Depending on the stream being generated on.

#### `kgens::gen<T>& kgens::gen::until(T);`

Returns a reference to a new generator object. This object will generate until `yield()` returns a value greater than the argument to `until`. T must satisfy `LessThanComparable<T>` for this.

#### `kgens::gen<T>& kgens::gen::until(Predicate f)`

Returns a reference to a new generator object that will generate until the predicate `f` is satisfied. `Predicate` is `bool (*f)(T)`.

#### `kgens::gen<T>& kgens::gen::until_n(int)`

Returns a reference to a new generator object that will generate `n` amount of times. 

#### `kgens::gen<T>& kgens::gen::filter(Predicate f)`

Returns a reference to a new generator object that will filter according to predicate `f` that was passed. `Predicate` is `bool (*f)(T)`.

#### `kgens::gen<T>& kgens::gen::map(Mapper m)`

Returns a reference to a new generator object that will map `T` to a different value, as specified by mapper `m`. `Mapper` is `U (*f)(T)` where `U` is any given type.
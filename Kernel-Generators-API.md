## The `kgens::gen` class

To define a generator, you extend the `kgens::gen` class and define `yield()`. Here is an example bare-bones class with a constructor and a yield() function.

**Example:**
```cpp
template <typename T>
class FooGenerator<T> : kgens::gen<T> {
   public:
      // constructor, defaults to no threading
      FooGenerator(T t, thread_num N = 0) : kgens::gen{N}, var{t} {}

      // define how and what to generate
      T yield() {
         return T{var++};
      }

   private:
   /* state variables for the generator	*/
      T var;
}
```

`FooGenerator` can then be instantiated as follows:
```
FooGenerator<int> gen{1000, thread_num{4}};
```

## Functions supported by `kgens::gen<T>`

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
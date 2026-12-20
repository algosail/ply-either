# @plylang/either

Right-biased disjoint union (Left a | Right b) for typed errors and branching, with full prelude instances.

- [Validation](#plylangeithervalidation)

### Types

#### `.data Either a b | Left a | Right b ;`

A value of one of two types: Left for a failure or first branch, Right for a result.

### Instances

- `Show a, Show b => Show ( Either a b )`
- `Setoid a, Setoid b => Setoid ( Either a b )`
- `Ord a, Ord b => Ord ( Either a b )`
- `Semigroup b => Semigroup ( Either a b )`
- `Functor ( Either a )`
- `Bifunctor Either`
- `Apply ( Either a )`
- `Chain ( Either a )`
- `Applicative ( Either a )`
- `Monad ( Either a )`
- `Alt ( Either a )`
- `Foldable ( Either a )`
- `Traversable ( Either a )`

### Words

#### `.def isLeft ( ( Either a b ) -- Bool ) ;`

True when the value is Left.

```ply
"err" Left isLeft  ' => true
1 Right isLeft     ' => false
```

#### `.def isRight ( ( Either a b ) -- Bool ) ;`

True when the value is Right.

```ply
1 Right isRight     ' => true
"err" Left isRight  ' => false
```

#### `.def either ( ( Either a b ) ( a -- c ) ( b -- c ) -- c ) ;`

Runs the deeper quotation on Left and the top quotation on Right.

```ply
5 Left [ 2 add ] [ 100 add ] either    ' => 7
5 Right [ drop 0 ] [ 100 add ] either  ' => 105
```

#### `.def fromLeft ( ( Either a b ) a -- a ) ;`

Extracts Left, or returns the default on Right.

```ply
"err" Left "ok" fromLeft  ' => "err"
1 Right "ok" fromLeft     ' => "ok"
```

#### `.def fromRight ( ( Either a b ) b -- b ) ;`

Extracts Right, or returns the default on Left.

```ply
5 Right 0 fromRight     ' => 5
"err" Left 0 fromRight  ' => 0
```

#### `.def fromLeft_ ( ( Either a b ) ( -- a ) -- a ) ;`

Extracts Left, or calls the fallback quotation on Right.

```ply
"err" Left [ "ok" ] fromLeft_  ' => "err"
1 Right [ "ok" ] fromLeft_     ' => "ok"
```

#### `.def fromRight_ ( ( Either a b ) ( -- b ) -- b ) ;`

Extracts Right, or calls the fallback quotation on Left.

```ply
5 Right [ 0 ] fromRight_     ' => 5
"err" Left [ 0 ] fromRight_  ' => 0
```

#### `.def hush ( ( Either a b ) -- ( Maybe b ) ) ;`

Discards Left and turns Right into Just.

```ply
5 Right hush     ' => 5 Just
"err" Left hush  ' => Nothing
```

#### `.def note ( ( Maybe b ) a -- ( Either a b ) ) ;`

Turns Just into Right and Nothing into Left with the given error.

```ply
5 Just "err" note   ' => 5 Right
Nothing "err" note  ' => "err" Left
```

#### `.def note_ ( ( Maybe b ) ( -- a ) -- ( Either a b ) ) ;`

Turns Just into Right and Nothing into Left using a lazy error quotation.

```ply
5 Just [ "err" ] note_   ' => 5 Right
Nothing [ "err" ] note_  ' => "err" Left
```

#### `.def blush ( ( Either a b ) -- ( Maybe a ) ) ;`

Discards Right and turns Left into Just.

```ply
"err" Left blush  ' => "err" Just
5 Right blush     ' => Nothing
```

#### `.def swapEither ( ( Either a b ) -- ( Either b a ) ) ;`

Swaps Left and Right.

```ply
1 Left swapEither   ' => 1 Right
1 Right swapEither  ' => 1 Left
```

#### `.def lefts ( ( Array ( Either a b ) ) -- ( Array a ) ) ;`

Keeps every Left value in order.

```ply
< "a" Left 1 Right "b" Left > lefts  ' => < "a" "b" >
```

#### `.def rights ( ( Array ( Either a b ) ) -- ( Array b ) ) ;`

Keeps every Right value in order.

```ply
< "a" Left 1 Right 2 Right > rights  ' => < 1 2 >
```

#### `.def partitionEithers ( ( Array ( Either a b ) ) -- ( Array a ) ( Array b ) ) ;`

Splits an array of Either values into Lefts (lower) and Rights (upper) in a single pass.

```ply
< "a" Left 1 Right "b" Left 2 Right > partitionEithers  ' => < "a" "b" > < 1 2 >
```

---

## @plylang/either/Validation

Applicative error-accumulating validation (Invalid e | Valid a).
Unlike Either, Apply accumulates all errors with Semigroup concat instead of short-circuiting.

### Types

#### `.data Validation e a | Invalid e | Valid a ;`

A validated result: Invalid holding accumulated errors, or Valid holding a value.

### Instances

- `Show e, Show a => Show ( Validation e a )`
- `Setoid e, Setoid a => Setoid ( Validation e a )`
- `Ord e, Ord a => Ord ( Validation e a )`
- `Functor ( Validation e )`
- `Bifunctor Validation`
- `Semigroup e => Apply ( Validation e )`
- `Semigroup e => Applicative ( Validation e )`
- `Semigroup e => Alt ( Validation e )`
- `Foldable ( Validation e )`
- `Traversable ( Validation e )`

### Words

#### `.def isValid ( ( Validation e a ) -- Bool ) ;`

True when the validation succeeded (Valid).

#### `.def isInvalid ( ( Validation e a ) -- Bool ) ;`

True when the validation failed (Invalid).

#### `.def validation ( ( Validation e a ) ( e -- c ) ( a -- c ) -- c ) ;`

Runs the deeper quotation on Invalid and the top quotation on Valid.

#### `.def toEither ( ( Validation e a ) -- ( Either e a ) ) ;`

Converts Validation to Either (Invalid -> Left, Valid -> Right).

#### `.def fromEither ( ( Either e a ) -- ( Validation e a ) ) ;`

Converts Either to Validation (Left -> Invalid, Right -> Valid).

#### `.def noteValidation ( ( Maybe a ) e -- ( Validation e a ) ) ;`

Turns Just into Valid and Nothing into Invalid with the given error.

#### `.def hushValidation ( ( Validation e a ) -- ( Maybe a ) ) ;`

Discards Invalid and turns Valid into Just.

#### `.def invalid1 ( e -- ( Validation ( Array e ) a ) ) ;`

Wraps a single error value into a one-element array Invalid.

#### `.def mapInvalid ( ( Validation e a ) ( e -- f ) -- ( Validation f a ) ) ;`

Maps a function over the error payload of an Invalid, leaving Valid unchanged.

#### `.def lift4 ( Apply f => ( f a ) ( f b ) ( f c ) ( f d ) ( a b c d -- r ) -- ( f r ) ) ;`

Combines four Apply containers left-to-right with a four-argument quotation.

```ply
"a" invalid1 "b" invalid1 [ sum2 ] lift2  ' => < "a" "b" > Invalid
10 okNum 20 okNum [ sum2 ] lift2          ' => 30 okNum
```


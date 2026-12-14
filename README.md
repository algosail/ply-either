# @plylang/either

Right-biased disjoint union (Left a | Right b) for typed errors and branching, with full prelude instances.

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


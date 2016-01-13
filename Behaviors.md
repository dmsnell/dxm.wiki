# Visual behaviors

These behaviors affect the way a card is dawn on the display.

## Setting the color

```
Color :: Card -> ColorValue -> Card
ColorValue :: ColorName | RGB | RGBA
ColorName :: Red | Orange | Yellow | Green | Blue | Purple | Brown | Black | White | Gray
RGB :: Percentage -> Percentage -> Percentage
RGBA :: Percentage -> Percentage -> Percentage -> Percentage
```

Adjusts the foreground color for text drawn in the card. Color value can be any of the standard color types.

```
TextCard `Red` -> Color Red
TextCard `Green` -> Color RGB 0 1 0
TextCard `Gray` -> Color RGBA 0 0 0 0.5
```

## Changing the opacity/transparency

```
Opacity :: Card -> OpacityPercentage -> Card
OpacityPercentage :: Percentage
```

Adjusts the opacity/transparency of the displayed card. Opacity value is fractional value between `0` and `1` representing how opaque the card ought to be, whereas `0` represents a full transparency and `1` represents a full opacity.

```
TextCard `Gray` -> Opacity 0.5
TextCard `Rose` -> Color Red -> Opacity 0.5
```

## Setting the position

```
Position :: Card -> PositionValue -> Card
PositionValue :: [AbsolutePosition] | [RelativePosition]
AbsolutePosition :: X | Y | XY
X :: Percentage
Y :: Percentage
XY :: Percentage -> Percentage
RelativePosition :: Top | Center | Bottom | Left | Middle | Right
```

Adjusts the display location for a card. Normally the cards are drawn with their content centered on the screen, but by using the `Position` behavior that can be chosen explicitly.

The `X` and `Y` positions indicate the percentage of the display width and height, respectively, at which to draw the card's contents, as measured from the center of the display. These values range from `-1` to `1` where `XY -1 -1` is the point at the top left corner of the display and `XY 1 1` is the point at the bottom right corner of the display. `XY` is shorthand for writing `Position X x -> Position Y y`.

Relative positions are approximately equal to setting the absolute positions for a fixed set of points, but differ when multiple cards are set to the same value. With the absolute positioning, the subsequent cards will be overlaid on top of one another. With relative positioning, however, a heuristic determines where to place the sequence of cards so that none overlap yet they are as close to the desired position as possible.

Positions are composable. The values for each successive position behavior scale to the maximum distance for the previous level. That is, `Card -> Position X -0.5 -> Position X 0.5` is equivalent to writing `Card -> Position -0.25`

```
CombinedCard
 - TextCard `False` -> Color Red -> Position Top Left
 - TextCard `True` -> Color Green -> Position Top Right
 - TextCard `1 + 3 = 5`

ImageCard `Click Target.png` -> Position XY 0.2 0.2

CombinedCard -> Position Right
 - TextCard `High` -> Position Y 0.25
 - TextCard `Average`
 - TextCard `Low` -> Position Y -0.25

CombinedSequence
 - TextCard `The` -> Position Left
 - TextCard `store` -> Position Left
 - TextCard `is` -> Position Left
 - TextCard `closed.` -> Position Left
```

# Control-logic behaviors

These behaviors affect the way cards progress in the sequence.

## Duration

```
Duration :: Card -> TimeValue -> Timed Card
TimeValue :: Rational -> TimeUnit
TimeUnit :: ms | s
```

Queues the progression to the next card after the given delay time.

```
TextCard `prime` -> Duration 40 ms
TextCard `target`
```

## Holding or overlaying over the previous card

```
Hold :: Card -> Card
Hold :: Card -> for TimeValue -> Timed Card
Hold :: Card -> for 1 card
Hold :: Card -> for Integer cards -> Persistent Card
```

Prevents resetting the display when progressing to the next card in a stack. If no parameters are given, the card will continue to persist until after the first card _without_ the `Hold` behavior progresses to the next card. Otherwise, a value can be given to specify how long to hold the card's contents on screen.

```
// Creates an overlay of two directions and a choice
TextCard `Left` -> Position Left -> Hold
TextCard `Right` -> Position Right -> Hold
TextCard `Choose a direction`

// Animates Chefs cook, _____ cook
TextCard `Chefs` -> Hold for 1 s
TextCard `cook`

// Animates a, ab, abc, bcd, cde
TextCard `a` -> Hold for 2 cards
TextCard `b` -> Hold for 2 cards
TextCard `c` -> Hold for 2 cards
TextCard `d` -> Hold for 1 card
TextCard `e`
```

## Picking a random card from a stack

```
PickFrom :: [Card] -> Card
```

Randomly selects a single card from a stack and returns it.

```
PickFrom Stack
 - TextCard `house`
 - TextCard `horse`
 - TextCard `hoarse`
```

## Scrambling or shuffling a stack

```
Shuffle :: [Card] -> [Card]
```

Randomly sorts the card stack.

```
Shuffle Stack
 - ImageCard `cat.jpg`
 - ImageCard `dog.jpg`
 - ImageCard `bird.jpg`
```
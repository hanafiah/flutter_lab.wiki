### 1. continue from lab 4
### 2: create FavoriteWidget class

The `FavoriteWidget` class manages its own state, so it overrides
`createState()` to create a `State` object. The framework calls `createState()`
when it wants to build the widget. In this example, `createState()` returns an
instance of `_FavoriteWidgetState`, which you'll implement in the next step.

```dart
class FavoriteWidget extends StatefulWidget {
  @override
  _FavoriteWidgetState createState() => _FavoriteWidgetState();
}
```

### Step 3: Subclass State

The `_FavoriteWidgetState` class stores the mutable data that can change over
the lifetime of the widget. When the app first launches, the UI displays a solid
red star, indicating that the lake has "favorite" status, along with 41 likes.
These values are stored in the `_isFavorited` and `_favoriteCount` fields:


```dart
class _FavoriteWidgetState extends State<FavoriteWidget> {
  bool _isFavorited = true;
  int _favoriteCount = 41;
  
}
```

The class also defines a `build()` method, which creates a row containing a red
`IconButton`, and `Text`.  You use IconButton (instead of `Icon`) because it
has an `onPressed` property that defines the callback function (`_toggleFavorite`) for handling a tap. You'll define the callback function next.

put the following code after ```int _favoriteCount = 41;```
```dart

  // ···
  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisSize: MainAxisSize.min,
      children: [
        Container(
          padding: EdgeInsets.all(0),
          child: IconButton(
            icon: (_isFavorited ? Icon(Icons.star) : Icon(Icons.star_border)),
            color: Colors.red[500],
            onPressed: _toggleFavorite,
          ),
        ),
        SizedBox(
          width: 18,
          child: Container(
          child: Text('$_favoriteCount'),
          ),
        ),
      ],
    );
  }

```

The `_toggleFavorite()` method, which is called when the `IconButton` is
pressed, calls `setState()`. Calling `setState()` is critical, because this
tells the framework that the widget’s state has changed and that the widget
should be redrawn. The function argument to `setState()` toggles the UI between
these two states:

- A `star` icon and the number 41
- A `star_border` icon and the number 40


```dart
void _toggleFavorite() {
  setState(() {
    if (_isFavorited) {
      _favoriteCount -= 1;
      _isFavorited = false;
    } else {
      _favoriteCount += 1;
      _isFavorited = true;
    }
  });
}
```


### Step 4: Plug the stateful widget into the widget tree

Add your custom stateful widget to the widget tree in the app's `build()`
method. First, locate the code that creates the `Icon` and `Text`, and delete
it and replace with ```FavoriteWidget()```


## 1. Add the `http` package

install the `http` package, add it to the dependencies section of the `pubspec.yaml`

```yaml
dependencies:
  http: <latest_version>
```

Import the http package.

<!-- skip -->
```dart
import 'package:http/http.dart' as http;
```

## 2. Make a network request

In this example, fetch a sample album from the
JSONPlaceholder using the http.get() method.


```dart
Future<http.Response> fetchAlbum() {
  return http.get('https://jsonplaceholder.typicode.com/albums/1');
}
```

The `http.get()` method returns a `Future` that contains a `Response`.

* `Future` is a core Dart class for working with
  async operations. A Future object represents a potential
  value or error that will be available at some time in the future.
* The `http.Response` class contains the data received from a successful
  http call.

## 3. Convert the response into a custom Dart object

While it's easy to make a network request, working with a raw
`Future<http.Response>` isn't very convenient. To make your life easier,
convert the `http.Response` into a Dart object.

### Create a `Album` class

First, create a `Album` class that contains the data from the
network request. It includes a factory constructor that
creates a `Album` from JSON.

```dart
class Album {
  final int userId;
  final int id;
  final String title;

  Album({this.userId, this.id, this.title});

  factory Album.fromJson(Map<String, dynamic> json) {
    return Album(
      userId: json['userId'],
      id: json['id'],
      title: json['title'],
    );
  }
}
```

### Convert the `http.Response` to a `Album`

Now, use the following steps to update the `fetchAlbum()`
function to return a `Future<Album>`:

  1. Convert the response body into a JSON `Map` with the `dart:convert`
     package.
  2. If the server does return an OK response with a status code of 200, then convert
     the JSON `Map` into a `Album` using the `fromJson()` factory method.
  3. If the server does not return an OK response with a status code of 200,
     then throw an exception. (Even in the case of a 404 Not Found server response,
     throw an exception. Do not return `null`. This is important when examining
     the data in `snapshot` as shown below.)


```dart
Future<Album> fetchAlbum() async {
  final response = await http.get('https://jsonplaceholder.typicode.com/albums/1');

  if (response.statusCode == 200) {
    // If the server did return a 200 OK response, then parse the JSON.
    return Album.fromJson(json.decode(response.body));
  } else {
    // If the server did not return a 200 OK response, then throw an exception.
    throw Exception('Failed to load album');
  }
}
```
## REST Api Server Source code
https://github.com/hanafiah/rest_api

## 1. Add the `http` package

install the `http` package, add it to the dependencies section of the `pubspec.yaml` . check latest version at https://pub.dev/packages/http

```yaml
dependencies:
  http: <latest_version>
```

## 2. replace main.dart
```
import 'package:flutter/material.dart';
import 'package:flutter_app_crud_rest/add_profile.dart';

import 'home.dart';

void main() => runApp(App());

GlobalKey<ScaffoldState> _scaffoldState = GlobalKey<ScaffoldState>();

class App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        primaryColor: Colors.purple,
        accentColor: Colors.purpleAccent,
      ),
      home: Scaffold(
        key: _scaffoldState,
        floatingActionButton: FloatingActionButton(
          onPressed: () {
            
            // Add your onPressed code here!
          },
          child: Icon(Icons.add),
          backgroundColor: Colors.purple,
        ),
        appBar: AppBar(
          title: Text(
            "Flutter CRUD API",
            style: TextStyle(
              color: Colors.white,
            ),
          ),

        ),
        // body: HomeScreen(),
      ),
    );
  }
}
```

## 3. create ```model/profile.dart``` 
```
import 'dart:convert';

class Profile {
  int id;
  String name;
  String email;

  // constructor
  Profile({this.id, this.name, this.email});

  // convert from json to profile
  factory Profile.fromJson(Map<String, dynamic> json) {
    return Profile(
      id: json['id'],
      name: json['name'],
      email: json['email'],
    );
  }

  Map<String, dynamic> toJson() {
    return {"id": id, "name": name, "email": email};
  }

  @override
  String toString() {
    return 'Profile{id: $id, name: $name, email: $email}';
  }
}


List<Profile> profileFromJson(String jsonData) {
  final data = json.decode(jsonData);
  return List<Profile>.from(data.map((item) => Profile.fromJson(item)));
}

String profileToJson(Profile data) {
  final jsonData = data.toJson();
  return json.encode(jsonData);
}
```

## 4. create ```rest/rest_profile.dart``` 
```
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

class ProfileApiService {
  final String baseUrl = "http://rest.katsini.com/api";
  http.Client client = http.Client();
}
```

### add get ```getProfiles()``` method into ```ProfileApiService class``` 
```
/**
   * Get /profile
   */
  Future<List<Profile>> getProfiles() async {
    final response = await client.get("$baseUrl/participants");
    if (response.statusCode == 200) {
      // If the server did return a 200 OK response, then parse the JSON.
      return profileFromJson(response.body);
    } else {
      // If the server did not return a 200 OK response, then throw an exception.
      throw Exception('Failed to load album');
    }
  }
```

### add get ```createProfile()``` method into ```ProfileApiService class``` 
```
  /**
   * create
   */
  Future<bool> createProfile(Profile data) async {
    final response = await client.post(
      "$baseUrl/participants",
      headers: {"content-type": "application/json"},
      body: profileToJson(data),
    );
    debugPrint(response.statusCode.toString());
    if (response.statusCode == 201) {
      return true;
    } else {
      return false;
    }
  }
```

### add get ```updateProfile()``` method into ```ProfileApiService class``` 
```
  /**
   * Update
   */
  Future<bool> updateProfile(Profile data) async {
    final response = await client.put(
      "$baseUrl/participants/${data.id}",
      headers: {"content-type": "application/json"},
      body: profileToJson(data),
    );
    if (response.statusCode == 200) {
      return true;
    } else {
      return false;
    }
  }
```

### add get ```deleteProfile()``` method into ```ProfileApiService class``` 
```
  /**
   * delete
   */
  Future<bool> deleteProfile(int id) async {
    final response = await client.delete(
      "$baseUrl/participants/$id",
      headers: {"content-type": "application/json"},
    );
    if (response.statusCode == 200) {
      return true;
    } else {
      return false;
    }
  }
```

## 5. create ```home.dart```
```
import 'package:flutter/material.dart';
import 'package:flutter_app_crud_rest/add_profile.dart';

import 'model/profile.dart';
import 'rest/rest_profile.dart';

class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}
```

### add ```_HomeScreenState()``` method into ```home.dart``` 
```
class _HomeScreenState extends State<HomeScreen> {
  BuildContext context;
  ProfileApiService apiService;

  @override
  void initState() {
    super.initState();
    apiService = ProfileApiService();
  }

  @override
  Widget build(BuildContext context) {
    this.context = context;
    return SafeArea(
      child: FutureBuilder(
        future: apiService.getProfiles(),
        builder: (BuildContext context, AsyncSnapshot<List<Profile>> snapshot) {
          if (snapshot.hasError) {
            return Center(
              child: Text(
                  "Something wrong with message: ${snapshot.error.toString()}"),
            );
          } else if (snapshot.connectionState == ConnectionState.done) {
            List<Profile> profiles = snapshot.data;
            return _buildListView(profiles);
          } else {
            return Center(
              child: CircularProgressIndicator(),
            );
          }
        },
      ),
    );
  }
}
```


### add ```_buildListView()``` method inside ```_HomeScreenState() class``` 
```
  Widget _buildListView(List<Profile> profiles) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 8.0, horizontal: 16.0),
      child: ListView.builder(
        itemBuilder: (context, index) {
          Profile profile = profiles[index];
          return Padding(
            padding: const EdgeInsets.only(top: 8.0),
            child: Card(
              child: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: <Widget>[
                    Text(
                      profile.name,
                      style: Theme.of(context).textTheme.title,
                    ),
                    Text(profile.email),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.end,
                      children: <Widget>[
                        FlatButton(
                          onPressed: () {
                            
                          },
                          child: Text(
                            "Delete",
                            style: TextStyle(color: Colors.red),
                          ),
                        ),
                        FlatButton(
                          onPressed: () {
                            
                          },
                          child: Text(
                            "Edit",
                            style: TextStyle(color: Colors.blue),
                          ),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
            ),
          );
        },
        itemCount: profiles.length,
      ),
    );
  }

```

### update ```_buildListView()``` edit and delete button to add the following action when user clicked on the button  

```
showDialog(
    context: context,
    builder: (context) {
      return AlertDialog(
        title: Text("Warning"),
        content: Text(
            "Are you sure want to delete data profile ${profile.name}?"),
        actions: <Widget>[
          FlatButton(
            child: Text("Yes"),
            onPressed: () {
              Navigator.pop(context);
              apiService
                  .deleteProfile(profile.id)
                  .then((isSuccess) {
                if (isSuccess) {
                  setState(() {});
                  Scaffold.of(this.context)
                      .showSnackBar(SnackBar(
                      content: Text(
                          "Delete data success")));
                } else {
                  Scaffold.of(this.context)
                      .showSnackBar(SnackBar(
                      content: Text(
                          "Delete data failed")));
                }
              });
            },
          ),
          FlatButton(
            child: Text("No"),
            onPressed: () {
              Navigator.pop(context);
            },
          )
        ],
      );
});
```

```
Navigator.push(context,
    MaterialPageRoute(builder: (context) {
        return FormAddScreen(profile: profile);
    })
);
```

## 6. create ```add_profile.dart```
```

import 'package:flutter/material.dart';
import 'package:flutter_app_crud_rest/rest/rest_profile.dart';

import 'model/profile.dart';

void main() => runApp(FormAddScreen());

final GlobalKey<ScaffoldState> _scaffoldState = GlobalKey<ScaffoldState>();

class FormAddScreen extends StatefulWidget {
  Profile profile;

  FormAddScreen({this.profile});

  @override
  _FormAddScreenState createState() => _FormAddScreenState();
}
```


### add ```_FormAddScreenState()``` method into ```add_profile.dart``` 
```
class _FormAddScreenState extends State<FormAddScreen> {
  bool _isLoading = false;
  ProfileApiService _apiService = ProfileApiService();
  bool _isFieldNameValid;
  bool _isFieldEmailValid;
  TextEditingController _controllerName = TextEditingController();
  TextEditingController _controllerEmail = TextEditingController();

  @override
  void initState() {
    if (widget.profile != null) {
      _isFieldNameValid = true;
      _controllerName.text = widget.profile.name;
      _isFieldEmailValid = true;
      _controllerEmail.text = widget.profile.email;
    }
    super.initState();
  }
}
```

### add ```build()``` method inside ```_FormAddScreenState() class``` 
```
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      key: _scaffoldState,
      appBar: AppBar(
        iconTheme: IconThemeData(color: Colors.white),
        title: Text(
          widget.profile == null ? "Form Add" : "Change Data",
          style: TextStyle(color: Colors.white),
        ),
      ),
      body: Stack(
        children: <Widget>[
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                _buildTextFieldName(),
                _buildTextFieldEmail(),
                Padding(
                  padding: const EdgeInsets.only(top: 8.0),
                  child: RaisedButton(
                    child: Text(
                      widget.profile == null
                          ? "Submit".toUpperCase()
                          : "Update Data".toUpperCase(),
                      style: TextStyle(
                        color: Colors.white,
                      ),
                    ),
                    onPressed: () {
                      if (_isFieldNameValid == null ||
                          _isFieldEmailValid == null ||
                          !_isFieldNameValid ||
                          !_isFieldEmailValid ) {
                        _scaffoldState.currentState.showSnackBar(
                          SnackBar(
                            content: Text("Please fill all field"),
                          ),
                        );
                        return;
                      }
                      setState(() => _isLoading = true);
                      String name = _controllerName.text.toString();
                      String email = _controllerEmail.text.toString();
                      Profile profile =
                      Profile(name: name, email: email);
                      if (widget.profile == null) {
                        _apiService.createProfile(profile).then((isSuccess) {
                          setState(() => _isLoading = false);
                          if (isSuccess) {
                            Navigator.pop(_scaffoldState.currentState.context);
                          } else {
                            _scaffoldState.currentState.showSnackBar(SnackBar(
                              content: Text("Submit data failed"),
                            ));
                          }
                        });
                      } else {
                        profile.id = widget.profile.id;
                        _apiService.updateProfile(profile).then((isSuccess) {
                          setState(() => _isLoading = false);
                          if (isSuccess) {
                            Navigator.pop(_scaffoldState.currentState.context);
                          } else {
                            _scaffoldState.currentState.showSnackBar(SnackBar(
                              content: Text("Update data failed"),
                            ));
                          }
                        });
                      }
                    },
                    color: Colors.orange[600],
                  ),
                )
              ],
            ),
          ),
          _isLoading
              ? Stack(
            children: <Widget>[
              Opacity(
                opacity: 0.3,
                child: ModalBarrier(
                  dismissible: false,
                  color: Colors.grey,
                ),
              ),
              Center(
                child: CircularProgressIndicator(),
              ),
            ],
          )
              : Container(),
        ],
      ),
    );
  }
```

### add ```_buildTextFieldName()``` method inside ```_FormAddScreenState() class``` 
```
  Widget _buildTextFieldName() {
    return TextField(
      controller: _controllerName,
      keyboardType: TextInputType.text,
      decoration: InputDecoration(
        labelText: "Full name",
        errorText: _isFieldNameValid == null || _isFieldNameValid
            ? null
            : "Full name is required",
      ),
      onChanged: (value) {
        bool isFieldValid = value.trim().isNotEmpty;
        if (isFieldValid != _isFieldNameValid) {
          setState(() => _isFieldNameValid = isFieldValid);
        }
      },
    );
  }
```

### add ```_buildTextFieldEmail()``` method inside ```_FormAddScreenState() class``` 
```
  Widget _buildTextFieldEmail() {
    return TextField(
      controller: _controllerEmail,
      keyboardType: TextInputType.emailAddress,
      decoration: InputDecoration(
        labelText: "Email",
        errorText: _isFieldEmailValid == null || _isFieldEmailValid
            ? null
            : "Email is required",
      ),
      onChanged: (value) {
        bool isFieldValid = value.trim().isNotEmpty;
        if (isFieldValid != _isFieldEmailValid) {
          setState(() => _isFieldEmailValid = isFieldValid);
        }
      },
    );
  }


```
## 7. change Edit and Delete text into icon
![](https://drive.google.com/file/d/11Fhm6BoZesUc0wnZq8r1sRF43PR4SHq-/view?usp=sharing)

## missing navigation?
```
Navigator.push(
        _scaffoldState.currentContext,
        MaterialPageRoute(builder: (BuildContext context) {
        return FormAddScreen();
    }),
);
```
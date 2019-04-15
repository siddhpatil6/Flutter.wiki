```
 void bookFlight(BuildContext context)
  {
    var alertDialog=AlertDialog(
      title: Text("Flight Booked successfully"),
      content: Text("have a pleasant Flight"),

    );
    showDialog(context: context,
    builder: (BuildContext context)=>alertDialog
    );
  }
```
```
ArrayList<String> list = new ArrayList<>();

list.add(1);

list.add(2);

String[] destArray = new String[list.size()];

strArray = list.toArray(destArray);
```
You should pass the new create the array with the list size, if the destArray's size is less than list size, toArray method will create a new array to return, if the destArray's size is not less than list size, it will return the destArray.

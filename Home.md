Welcome to the Belly Tracker wiki!

The idea of this app is to manage drink supply (food management will be in the future). Thus, each time user drinks he can add drink event into list for further review.

Drink event stores in _Drink_ class object that has such fields as time, volume and beverage name. Last one stores in its own class called _DrinkType_. Drink types have fields for name, alcohol proportion, sugar presence (boolean) and temperatue (is hot or not - also boolean).

SQLite & Android Room are used for storing db, Androidx Navigation Library for in-app navigation. Moreover MP Android Chart is used for statistics views.

## Thoughts on current architecture

* TaskLib has OK code
* main code is split in controller and view. The fundamental idea might have been good but the implementation is quite horrible with a very strong dependency between controllers and view
* Current implementation ocmpletely ignores how Qt and its model view paradigm are supposed to be used 


Using Qml will enforce a better model for separation of UI and logic and offer more flexibility for UI design

## Current ideas:
* Follow as strictly as possible: https://wiki.qt.io/Qt_Quick_Best_Practices
* Entire UI in QML. It is not possible to use QWidgets inside QML app
* Keep controller idea but controller should not have direct access to objects deep in QML. QML should use modelss and pulls data from controller (see best practice link above)
* Looks like actions should be defined in QML and read/set properties in or call methods in controller
* Controller will have two main list properties:
    * filteredTasks which is used as model for TaskListView
    * Tasks which will all contain all existings tasks
* Need to add a Python class to be used as model for FilterTreeView in QML (currently done in FilterView!)

Questions:
* Should dialogs be generated from controller or QML? controller for errors I guess, but what about file open?
-> I guess the texteditor from qml-examples is a good resource for basic functions of the UI: http://doc.qt.io/qt-5/qtquickcontrols-texteditor-qml-main-qml.html
I think, all dialogs should be written directly in qml.

* Its possibly letting qml manage the settings: http://doc.qt.io/qt-5/qml-qt-labs-settings-settings.html
    Do you want to keep this in python or use qml? 

** as you want, if you think it is better in qml we can try

* how about themeing support? do you want to keep the icons, colors etc.? 

** I added an issue for that. 

* How should we integrate python and qml? Export an instance or a class to qml or create a qmlplugin?


** What do you mean? Can you explain your particular issue in a bug request in qtodotxt2? in the best practice above they advice to avoid deep integration and use properties as much as possible. so far I could use properties for everything but one place where I added a method on maincontroller
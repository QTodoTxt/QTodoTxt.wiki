# User Documentation
## Prerequisites

If you don't use the package for your distribution, you can still run QTodoTxt without installation but you will need to install manually two things: python and pyside.

To install on Linux:
- Install PySide (in ubuntu: "sudo apt-get install python-pyside")

To install on Windows:
- Install [Python 2.7](http://www.python.org/download/)
- Install [PySide (for Python 2.7)](http://qt-project.org/wiki/PySide_Binaries_Windows)

## Run it !
If you installed QTodoTxt with binary package you have an executable in your path. Just run it.

For manual install:
* On Linux: execute 'bin/qtodotxt'
* On Windows: execute 'bin/qtodotxt.pyw'

Command line arguments support:
* -f/--file - allows opening a file from the command line
* -q/--quickadd - opens the add-task dialog and exits the application when done

## Use it!
### Useful shortcuts
* **Create Task**: Inser, Ctrl+n or Ctrl+i
* **Delete Task**: Delete
* **Complete Task**: c or x
* **Edit Task**: Enter
* **Save List**: Strg+S
* **Search Tasks**: Ctrl+f

### Behaviour description
* **Hyperlinks**: Are recognized automatically if starting with 'http://', 'https://', 'ftp://', etc.
* **Sorting**: Is done automatically at first on priorities and within this order alphabetically
* **Due dates format**: "due:YYYY-MM-DD" (other formats can lead to strange behaviour)
* **Due dates color**: red = today or past; orange = within the following week; black = more than one week

## Tips!
* **Distraction-Free Priorities:**  To focus on a single priority, such as (A) tasks, type (A), A), or (A in the search filter.  Clicking on a project or context will now show just the (A) priorities, which is great if you want to focus on your top priorities without distraction.  Best part is that the filter criteria remains until you reset it!
* **DropBox Integration:**  QTodoTxt works well with DropBox.  Here is a helpful hint when using DropBox, especially if you make changes to your todo.txt file remotely:  Your remote changes will not be reflected in your running QTodoTxt automatically.  Exit QTodoTxt, then re-load it to see your remote changes.  QTodoTxt doesn't have an auto-refresh capability as of this writing.


# Building QTodoTxt Binaries

This page will show you how to build a binary version of QTodoTxt for:
* Mac OS X
* Windows
* Debian

For each environment you have to check before that you can run QTodoTxt from command line with no errors. See [User Documentation](https://github.com/mNantern/QTodoTxt/wiki) for more details.


# Mac OS X
We will build the package with py2app and [DMG Architect](https://itunes.apple.com/fr/app/dmg-architect-disk-builder/id426104753).

1. From packaging/MacOs run `python setup.py py2app`
2. Open packaging/MacOs/build.dmgpkg with DMG Architect and press the button **Build** and then **Finalize**
3. Binary app is in dist/qtodotxt.app and the package is in your DMG directory (`/Users/matt/Documents/DMG Architect` for me)


# Windows
We will build the package with py2exe and [Inno Setup](http://www.jrsoftware.org/isinfo.php).
Also, [PyQT5](https://www.riverbankcomputing.com/software/pyqt/download5) and [SIP](https://www.riverbankcomputing.com/software/sip/download) is required.  

Hint: if using QT enabled [WinPython](http://winpython.github.io/) all Python related depenencies are already met.

1. Open file `\packaging\Windows\setup.py` and modify [data_files] section to reflect your Python installation configuration. (Set paths pointing to `qwindows.dll`, `qoffscreen.dll` and `qminimal.dll`)
2. From packaging/Windows run `python.exe setup.py py2exe`
3. Open packaging/Windows/installer.iss with Inno Setup and press the button **Run**
4. The package is in `packaging\Windows\build\installer`


# Debian
And last but never least Linux packaging:

1. Go to packaging/Debian and run as root `python buildDebPackage.py <tag>` . For 1.3.0 you will run `python buildDebPackage.py 1.3.0`.
2. Your package should be in /tmp/. Run the command `lintian <package_path>` to check for errors in packaging.

## What platforms are supported?

Current IntraMaps Roam only runs on Windows based devices (tablet or desktop)

**Note:** Not Windows RT devices.

## No Android?

On the wish list. The gaol would be to have QGIS complied against Qt5 and use the new QML2 for a slick interface.  Roam as is, using QWidgets, could be ported to Android once two things are worked out:

1. Building QGIS libs for android
2. Creating a Python application for Android using the QGIS libs

## Only point capture?

Yes only in the first release but lines and polygons are planned, see ticket [[#62|https://github.com/DMS-Aus/Roam/issues/62]].  Happy to accept a pull request if you do implement this before us.

## Do I need to install QGIS or Python on the client?

Nope. IntraMaps Roam is a fully standalone Python application that bundles everything it needs into a single folder, include PyQt, gdal, QGIS, and even Python.  Fancy.

## I have a cool feature, will you accept pull requests

Yes pull requests will be accepted, provided they fit in with the overall goal of the project. IntraMaps Roam is fully open source (GPL) and that is part of the culture.  
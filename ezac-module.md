The "ezac" module contains the base storage class, a menu to access the various resources and some utility functions.
This module does not offer user functionality itself.

/Form/EzacHoofdMenuForm implements a drupal form with links to several other ezac modules:
leden - management of the member information
kisten - management of the aircraft fleet
rooster - management of the roster
starts - management of the flight logbook
vba - flight school and operations instructor logs and member proficiency information (voortgang en bevoegdheid administratie)
To be added:
passagiers - reservation for introduction flights
reservering - reservations for club members' flights, working slots or other assets

/Model/EzacStorage - implements the base class to access the ezac database, which can be kept outside the drupal database
It implements __construct which can also be used to read database entries, create, read (deprecated), update, delete and index methods.
This class is extended by resource classes for the other ezac modules, which add the required table name to the methods.

/Util/EzacUtil - implements support functions for the ezac modules


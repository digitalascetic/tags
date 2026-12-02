# CHANGELOG

7.0.0
-----
* Requires Symfony ^7.4 and PHP ^8.2.
* `TaggableSubscriber` is registered as a Doctrine event listener instead of a subscriber.
* Added the native return types required by Symfony 7 (configuration, commands, extension, event subscribers).
* Serializer and routing attributes are imported from their `Attribute` namespaces.

6.2.0
-----
* Symfony 6.2 compatibility.

2.2.1
-----
* Revert last version.

2.2.0
-----
* TagService stores classes implementing ITagRelationship interface. Useful to query over all classes.

2.1.1
-----
* TaggableTrait tag property as protected.

1.0.0
-----
* First version of bundle. See testing fore more information.

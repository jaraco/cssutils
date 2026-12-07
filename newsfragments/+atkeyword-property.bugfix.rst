Fixed a ``TypeError`` raised when an at-keyword appeared inside a property name or priority, for example ``a{b@c:d}``; it is now reported as a syntax error like other malformed names.

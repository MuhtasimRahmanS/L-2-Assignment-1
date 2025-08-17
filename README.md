1. Differences between Interfaces and Types in TypeScript

# Interfaces

Used mainly for describing object shapes.

Can be extended.

Can be merged if declared multiple times.

Commonly used with classes.

# Types

More flexible.

Can represent unions, intersections, primitives, and tuples.

Cannot be re-opened or merged after being declared.

2. What is the use of the keyof keyword in TypeScript?

keyof creates a union type of all property keys of an object type.

Useful for type-safe property access.

Prevents invalid key usage.

Adds compile-time safety.

Helps when writing reusable utility functions.

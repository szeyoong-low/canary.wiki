## Fed up with dynamically typed languages
## Python's OOP and type system are horrid, FP is terrible
- Types are imported as objects
- Abstract classes need abstract methods, you cannot declare that you are implementing a protocol (interface), and Literals are not considered subtypes of strings. So I couldn't make `AnalysisFunction` an abstract class that must have the discriminating field.
- Pylance doesn't enforce Liskov substitution in basic mode
- FP creates instances of weird classes

## TypeScript is just plain weird
- Discriminated unions and type guards
- Functions signatures for props are just horrid
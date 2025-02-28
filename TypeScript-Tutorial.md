# TypeScript Simple Types

**Type Assignment**
When creating a variable, there are two main ways TypeScript assigns a type:

* Explicit
* Implicit

**Explicit**- writing out the type:
`let firstName: string = "Dylan";`

**Implicit** - TypeScript will "guess" the type, based on the assigned value:
`let firstName = "Dylan";`

## TypeScript Special Types
### Type: any
**any **is a type that disables type checking and effectively allows all types to be used.

```
let v: any = true;
v = "string"; // no error as it can be "any" type
Math.round(v); // no error as it can be "any" type
```
### Type: unknown
**unknown** is a similar, but safer alternative to any.

TypeScript will prevent unknown types from being used, as shown in the below example:
```
let w: unknown = 1;
w = "string"; // no error
w = {
  runANonExistentMethod: () => {
    console.log("I think therefore I am");
  }
} as { runANonExistentMethod: () => void}
// How can we avoid the error for the code commented out below when we don't know the type?
// w.runANonExistentMethod(); // Error: Object is of type 'unknown'.
if(typeof w === 'object' && w !== null) {
  (w as { runANonExistentMethod: Function }).runANonExistentMethod();
}
// Although we have to cast multiple times we can do a check in the if to secure our type and have a safer casting
```
## TypeScript Arrays

```
const names: string[] = [];
names.push("Dylan"); // no error
// names.push(3); // Error: Argument of type 'number' is not assignable to parameter of type 'string'.
```
###  Readonly
The readonly keyword can prevent arrays from being changed.

```
const names: readonly string[] = ["Dylan"];
names.push("Jack"); // Error: Property 'push' does not exist on type 'readonly string[]'.
// try removing the readonly modifier and see if it works?
```

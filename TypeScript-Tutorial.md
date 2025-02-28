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


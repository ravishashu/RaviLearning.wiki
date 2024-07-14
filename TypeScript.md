Sure! Here are some common TypeScript interview questions along with their answers:

### Basic Questions

**1. What is TypeScript?**
   - **Answer**: TypeScript is a strongly typed superset of JavaScript that compiles to plain JavaScript. It adds optional static types, classes, interfaces, and other features that help in building large-scale applications.

**2. What are the main advantages of using TypeScript?**
   - **Answer**: The main advantages include:
     - **Static Typing**: Helps catch errors at compile time rather than at runtime.
     - **Improved Tooling**: Better IntelliSense, code navigation, and refactoring support.
     - **Modern JavaScript Features**: Supports ECMAScript 6 and later features.
     - **Enhanced Readability and Maintainability**: Clearer and more robust code with interfaces and types.
     - **Large Ecosystem**: Integrates with existing JavaScript libraries and frameworks.

**3. How do you declare a variable in TypeScript?**
   - **Answer**: Variables in TypeScript can be declared using `let`, `const`, or `var` along with a type annotation. For example:
     ```typescript
     let name: string = 'John';
     const age: number = 30;
     var isEmployed: boolean = true;
     ```

**4. What is an interface in TypeScript?**
   - **Answer**: An interface is a way to define a contract for an object, specifying the types of its properties and methods without providing the implementation. For example:
     ```typescript
     interface Person {
       name: string;
       age: number;
       greet(): void;
     }
     ```

**5. What is a class in TypeScript?**
   - **Answer**: A class in TypeScript is a blueprint for creating objects with properties and methods. It can have constructors, methods, and fields. For example:
     ```typescript
     class Animal {
       name: string;
       constructor(name: string) {
         this.name = name;
       }
       makeSound(): void {
         console.log(`${this.name} makes a sound.`);
       }
     }
     ```

### Intermediate Questions

**6. What is the difference between `interface` and `type` in TypeScript?**
   - **Answer**: Both `interface` and `type` can be used to define the shape of an object. However:
     - **Interface**: Preferred for defining object shapes and can be extended or implemented by classes.
     - **Type**: More flexible, can represent a union, intersection, or tuple. Type aliases cannot be reopened to add new properties.

**7. What are generics in TypeScript?**
   - **Answer**: Generics allow you to create reusable components that can work with any data type. They enable types to be parameters when defining classes, interfaces, and functions. For example:
     ```typescript
     function identity<T>(arg: T): T {
       return arg;
     }
     let output = identity<string>('Hello');  // 'Hello'
     ```

**8. How does TypeScript support modules?**
   - **Answer**: TypeScript supports modules to organize code into self-contained units. Modules can export and import other modules using `export` and `import` keywords. For example:
     ```typescript
     // module.ts
     export class MyClass {
       constructor() {}
     }

     // main.ts
     import { MyClass } from './module';
     const myClassInstance = new MyClass();
     ```

**9. What are decorators in TypeScript?**
   - **Answer**: Decorators are special declarations that can be attached to classes, methods, accessor properties, or parameters. They are a form of metaprogramming that allows modifying the behavior of the element they are attached to. For example:
     ```typescript
     function Log(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
       const originalMethod = descriptor.value;
       descriptor.value = function (...args: any[]) {
         console.log(`Calling ${propertyKey} with`, args);
         return originalMethod.apply(this, args);
       };
     }

     class Example {
       @Log
       sayHello(message: string): void {
         console.log(message);
       }
     }
     ```

**10. How do you handle asynchronous operations in TypeScript?**
   - **Answer**: Asynchronous operations in TypeScript can be handled using `async` and `await`, Promises, or other asynchronous patterns. For example:
     ```typescript
     async function fetchData(url: string): Promise<any> {
       const response = await fetch(url);
       return response.json();
     }

     fetchData('https://api.example.com/data')
       .then(data => console.log(data))
       .catch(error => console.error(error));
     ```

### Advanced Questions

**11. What are type guards in TypeScript?**
   - **Answer**: Type guards are functions or expressions that perform runtime checks to ensure a variable is of a specific type. They help TypeScript infer types in a more specific manner. For example:
     ```typescript
     function isString(value: any): value is string {
       return typeof value === 'string';
     }

     function example(value: string | number) {
       if (isString(value)) {
         console.log(value.toUpperCase()); // TypeScript knows value is a string here
       } else {
         console.log(value.toFixed(2)); // TypeScript knows value is a number here
       }
     }
     ```

**12. What is the difference between `unknown` and `any` types in TypeScript?**
   - **Answer**: 
     - `any`: Disables all type checking, allowing any type to be assigned to a variable.
     - `unknown`: Similar to `any`, but requires type assertions or checks before using the value, making it safer by ensuring explicit type handling.
     ```typescript
     let anyValue: any = 'Hello';
     anyValue = 42; // No error

     let unknownValue: unknown = 'Hello';
     unknownValue = 42; // No error
     if (typeof unknownValue === 'string') {
       console.log(unknownValue.toUpperCase()); // Type assertion is required
     }
     ```

**13. How do you enforce strict type-checking in TypeScript?**
   - **Answer**: Strict type-checking can be enforced by enabling strict mode in the `tsconfig.json` file. This includes options like `strictNullChecks`, `noImplicitAny`, `strictBindCallApply`, and more. For example:
     ```json
     {
       "compilerOptions": {
         "strict": true
       }
     }
     ```

**14. How can you create and use namespaces in TypeScript?**
   - **Answer**: Namespaces are used to organize code into logical groups and prevent name collisions. They are defined using the `namespace` keyword. For example:
     ```typescript
     namespace Utils {
       export function log(message: string): void {
         console.log(message);
       }
     }

     Utils.log('Hello, Namespace!');
     ```

**15. What are mapped types in TypeScript?**
   - **Answer**: Mapped types allow you to create new types by transforming existing types. They use type operators and are useful for creating variations of types. For example:
     ```typescript
     type ReadOnly<T> = {
       readonly [P in keyof T]: T[P];
     };

     interface User {
       id: number;
       name: string;
     }

     const user: ReadOnly<User> = { id: 1, name: 'Alice' };
     // user.id = 2; // Error: Cannot assign to 'id' because it is a read-only property.
     ```

Feel free to ask for more questions or for more detailed explanations on any topic!
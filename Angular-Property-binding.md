Property binding in Angular is a technique used to bind data from a component to an element property in the DOM. It allows you to dynamically set values for HTML attributes, DOM properties, and even Angular directives.

### Syntax

The syntax for property binding is:

```html
[elementProperty]="componentProperty"
```

- **`elementProperty`**: The target property on the HTML element you want to bind to.
- **`componentProperty`**: The source property from your Angular component.

### Example

Here's a complete example demonstrating property binding in Angular.

1. **Create a new Angular component** (if you don't have one already):

```bash
ng generate component my-property-binding
```

2. **Edit the `my-property-binding.component.ts` file** to define some properties:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-my-property-binding',
  templateUrl: './my-property-binding.component.html',
  styleUrls: ['./my-property-binding.component.css']
})
export class MyPropertyBindingComponent {
  isDisabled: boolean = true;
  imgUrl: string = 'https://via.placeholder.com/150';
  buttonText: string = 'Click Me';
}
```

3. **Edit the `my-property-binding.component.html` file** to use property binding:

```html
<div>
  <!-- Binding to the 'disabled' property of the button -->
  <button [disabled]="isDisabled">{{ buttonText }}</button>

  <!-- Binding to the 'src' property of the image -->
  <img [src]="imgUrl" alt="Placeholder Image">

  <!-- Binding to the 'textContent' property of the paragraph -->
  <p [textContent]="buttonText"></p>
</div>
```

### Explanation

- **`[disabled]="isDisabled"`**: This binds the `isDisabled` property from the component to the `disabled` attribute of the button. If `isDisabled` is `true`, the button will be disabled.
- **`[src]="imgUrl"`**: This binds the `imgUrl` property from the component to the `src` attribute of the image.
- **`[textContent]="buttonText"`**: This binds the `buttonText` property from the component to the `textContent` property of the paragraph.

### Running the Application

1. Make sure your Angular application is running:

```bash
ng serve
```

2. Navigate to `http://localhost:4200/` in your web browser, and you should see the elements reflecting the bound properties from the component.

Property binding is essential in Angular for dynamically setting element properties based on component state and for making your application more interactive and responsive to data changes.
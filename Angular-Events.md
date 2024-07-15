I have create a function ButtonClick()
```TS
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { DemoComponent } from './demo/demo.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, DemoComponent],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  title = 'a17';

  ButtonClick()
  {
    alert("Button Click");
  }
}
```
 (click)="ButtonClick()" will bind the click event to function ButtonClick()
```HTML
<button (click)="ButtonClick()" >click</button>
```

(click)="ButtonClick()" is call event binding

(dblclick) is Mouse double click
(mouseleave) is Mouse leave
(mouseover) is Mouse Over

## Key Board Events

Calling the function
```HTML
<input (keydown)="Down()" (keypress)="Press()" (keyup)="Up()"/>`
```
TS Functions
```TS
Down() {
    
    console.log("Down");
  }
  
  Up() {
   console.log("up")

  }
  
  Press()
  {
    console.log("press")
  }
```
HTML
# $event
Calling the function
```HTML
<input type="text"  (keyup)= "onEvent($event)"/>
```
TS
``` TS
onEvent(e:any) {
 
console.log(e);
console.log(e.target.value);
}
```

`(keydown.shift.y)= "isShift()"` Shift + Y is pressed
## Two way binding [(ngModel)]
```TS
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { DemoComponent } from './demo/demo.component';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, DemoComponent,FormsModule],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
title = 'a17';
inputtext: string = "";
}
```

HTML

```html
<input type="text" [(ngModel)] = "inputtext" />
<br/>
{{inputtext}}
```

